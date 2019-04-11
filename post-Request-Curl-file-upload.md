curl with post and file upload
curl -v -H "Content-Type:multipart/form-data" -F "dctmConnectionModel=@mydata.json;type=application/json" -F "uploadFile=@C:/Users/Public/Pictures/Sample Pictures/sal5mb.docx;type=text/plain"  http://localhost:8080/TririgaDctmFile/uploadDocument




{"docBaseUrl":"https://dev-dctmtri.wal-mart.com/jp/docrest/",
"repository":"dmtririga_ja",
"repoUserName":"svcdctmjptstrest",
"repoPassword":"tywVG9C8W+58YgYbgnT5nw==",
"action":"2",
"requestParams":"jpdoc11,https://dev-dctmtri.wal-mart.com/jp/webtop/drl/objectId/0b015f958001e40d,wm_jp_work_complete"
}

@RequestPart DctmConnectionModel  dctmConnectionModel,@RequestPart (value="uploadFile") MultipartFile uploadFile