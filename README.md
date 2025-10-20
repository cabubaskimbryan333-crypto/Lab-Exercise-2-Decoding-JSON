# Lab-Exercise-2-Decoding-JSON
<?php
// Step 2: Declare a JSON string
$jsonString = '{"name": "Maria", "age": 25, "email": "maria@example.com"}';

// Step 3: Decode JSON into PHP object
$obj = json_decode($jsonString);

// Step 3: Decode JSON into associative array
$array = json_decode($jsonString, true);

// Step 4: Display values
echo "Object: " . $obj->name . "<br>";
echo "Array: " . $array['email'] . "<br>";
?>
