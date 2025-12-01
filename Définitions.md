Depuis la version 1.3, ScrabbHelper utilise une base de données de définitions provenant du Wiktionnaire afin d'enrichir le mode "Validité".

Voici le script utilisé pour l'extraction des définitions : 
```php
<?php
// CUSTOMISE VARIABLES HERE
$input_file = "csw24.txt";
$output_file = "output_en.json";
$language = "en";

// GLOBAL VARIABLES
$cachedDef = "";

// FUNCTIONS
function getAccentuatedWord($word, $lang = "fr"){
	$url = "https://$lang.wiktionary.org/w/api.php?action=query&format=json&list=search&srsearch=" . $word;
	$context = stream_context_create([
		'http' => [
			'header' => "User-Agent: Mozilla/5.0\r\n",
			'timeout' => 10
		]
	]);
	$search_results = @file_get_contents($url, false, $context);

	$data = json_decode($search_results, true);
	$results = $data['query']['search'];

	foreach($results as $result){
		$accentuatedWord = $result['title'];

		// Check 1: First result should match input
		$unaccentuated = strtolower(iconv('UTF-8', 'ASCII//TRANSLIT', $accentuatedWord));
		if($unaccentuated != $word) break;

		// Check 2: Result shoudn't be a proper noun
		if(preg_match('/[A-Z]/', $accentuatedWord)) continue;

		// Check 3: Result should contain a French section
		global $cachedDef;
		$cachedDef = getDefs($accentuatedWord, $lang, true);
		if($cachedDef == "ERROR_001") continue;

		// Check passed: return accentuated word
		return $accentuatedWord;
	}

	// Default output: No result found
	return "NO_ACCENTUATED_WORD_FOUND";
}

function getDefs($word, $lang = "fr", $alreadyAccentuated = false){
	// Step 1: Get page extract from Wiktionary API
	$word = strtolower($word);
	$url = "https://$lang.wiktionary.org/w/api.php?action=query&format=json&prop=extracts&titles=" . urlencode($word);
	$context = stream_context_create([
		'http' => [
			'header' => "User-Agent: Mozilla/5.0\r\n",
			'timeout' => 10
		]
	]);
	$json = @file_get_contents($url, false, $context);

	// If Wiktionary rejects, wait 1 minute and retry
	if(!$json){
		$now = date("Y-m-d H:i:s", time());
		file_put_contents("progress.log", "[$now] [$word] Wiktionary rejects request, waiting 1 min…\n", FILE_APPEND);
		sleep(60);
		return getDefs($word);
	}

	// Step 2: Parse JSON to get extract
	$data = json_decode($json, true);
	$pages = $data['query']['pages'];
	$page = reset($pages);
	if(isset($page['extract'])){
		$extract = $page['extract'];
	} else {
		$accentuatedWord = getAccentuatedWord($word, $lang);
		if($accentuatedWord == "NO_ACCENTUATED_WORD_FOUND") return "ERROR_004"; // ERROR_004: No accentuated word found (from word without page)!
		global $cachedDef;
		return "[" . $accentuatedWord . "]\\n" . $cachedDef;
	}

	// Step 3: Extract definitions from extracted HTML
	// Step 3a: RegEx
	$regex1 = $lang == "fr" ? '/<h2\b[^>]*><span id="fr">Français<\/span><\/h2>(.*?)(?=<h2|$)/s' : '/<h2\b[^>]*>English<\/h2>(.*?)(?=<h2|$)/s';
	$regex2 = $lang == "fr" ? '/<ol>(.*?)<\/ol>/s'                                               : '/<ol>(.*?)<\/ol>/s'; # Wrong in English
	$regex3 = $lang == "fr" ? '/<li[^>]*>(.*?)(?:<ul>(.*?)<\/ul>)?<\/li>/s'                      : '/<li>(.*?)(?:<ul>(.*?)<\/ul>)?<\/li>/s'; # Wrong in English

	// Step 3b: First filter: Only the language section
	$extract_lang = preg_match($regex1, $extract, $matches);
	if($extract_lang){
		$extract_lang = $matches[1];
	} else {
		if($alreadyAccentuated) return "ERROR_001"; // ERROR_001: No language section found and already accentuated!
		$accentuatedWord = getAccentuatedWord($word, $lang);
		if($accentuatedWord == "NO_ACCENTUATED_WORD_FOUND") return "ERROR_005"; // ERROR_005: No accentuated word found (from word without French)!
		global $cachedDef;
		return "[" . $accentuatedWord . "]\\n" . $cachedDef;
	}

	// Step 3c: Second filter: Get ordered lists
	$extract_ol = preg_match_all($regex2, $extract_lang, $matches);
	if(!$extract_ol){ return "ERROR_002"; } // ERROR_002: No ordered list found!
	$ol = "";
	foreach($matches[1] as $match){ $ol .= $match . "\n"; }

	// Step 3d: Third filter: Get list items
	$li = preg_match_all($regex3, $ol, $matches);
	if(!$li){ return "ERROR_003"; } // ERROR_003: No definition found!

	// Step 3e: Clean up definitions
	$definitions = [];
	foreach($matches[1] as $match){
		$definition = $match;
		if(!$definition) continue;
		$definition = preg_replace('/<math.*<\/math>/s', "*math*", $definition);
		$definition = strip_tags($definition);
		$definition = trim($definition);
		$definition = str_replace("\\", "\\\\", $definition);
		$definition = str_replace("\"", "\\\"", $definition);
		$definition = str_replace("\n", " – ", $definition);
		$definition = str_replace("\t", " ", $definition);
		$definitions[] = $definition;
	}

	// Step 4: Format definitions as numbered list
	$string = "";
	$i = 1;
	foreach($definitions as $definition){ $string .= $i++ . ". " . $definition . "\\n"; }

	// Step 5: Return definitions
	return $string;
}

// MAIN SCRIPT
$lines = file($input_file, FILE_SKIP_EMPTY_LINES);

$time_start = time();
$progress_now = 0;
$progress_goal = count($lines); // Nombre de lignes du fichier
$output_json = file($output_file);
if($output_json != null && count($output_json) >= 1){
	$already_done = count($output_json) - 1; // Exclude the last empty entry
	$progress_goal -= $already_done;
}else{
	$already_done = 0;
	file_put_contents($output_file, "{\n");
}

for($line_number = $progress_now + $already_done; $line_number < count($lines); $line_number++){
	$word = trim($lines[$line_number]);
	$def = getDefs($word, $language);
	file_put_contents($output_file, "\t\"$word\": \"$def\"" . ($line_number!=count($lines)-1 ? "," : "") . "\n", FILE_APPEND);
	$progress_now++;
	if($progress_now % 100 == 1){
		$now = date("Y-m-d H:i:s", time());
		$elapsed = time() - $time_start;
		$remaining = ($progress_goal - $progress_now) * $elapsed / $progress_now;
		$eta = time() + $remaining;
		$eta = date("Y-m-d H:i:s", $eta);
		$days = floor($remaining / 86400);
		$remaining = $days . "d " . gmdate("H:i", $remaining);
		file_put_contents("progress.log", "$progress_now / $progress_goal @ $now (ETA: $eta | $remaining hrs)\n", FILE_APPEND);
	}
}

file_put_contents($output_file, "}", FILE_APPEND);
```