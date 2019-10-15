Extract string value from a map:
String version = map.keySet().stream()
		.filter(key -> key.equals("key"))
		.map( key -> map.get("key"))
		.findFirst().orElse("").toString()