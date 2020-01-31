(@RequestPart Model model, @RequestPart (value="uploadFile") MultipartFile uploadFile		Files.deleteIfExists(file.toPath());

AtomicReference<Map<String, String>> uploadFileMap = new AtomicReference<>() ;
 Predicate noOfFiles =   n -> Arrays.asList(uploadFile).size() <=8 ;

Arrays.asList(uploadFile).stream().parallel().
	                                filter(noOfFiles).
					forEach((Consumer<? super MultipartFile>)file -> {
						try
						{
							response = uploadFile(Model, file);
							if(Response.getUploadFile() != null)
							{
								uploadFileMap.set(Response.getUploadFile());
								uploadedFiles.add(uploadFileMap.get());
								uploadResponse.setFiles(uploadedFiles);
							}
							else
							{
								uploadResponse = Response; 
							}
						}

curl -k -v -H "Content-Type:multipart/form-data" -F "Model=@mydata.json;type=application/json" -F "uploadFile=@C:/Users/vn50e4z/KV/Project/SampleFiles/1mb.doc;type=text/plain" 'https://localhost:9443/uploadDocument'


