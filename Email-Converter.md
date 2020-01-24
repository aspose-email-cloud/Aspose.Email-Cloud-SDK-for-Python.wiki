Aspose.Email Cloud supports different Email message file formats:
- EML
- MSG
- MHTML
- HTML

Email message file can be downloaded from the Storage in any of these formats (use [get_email_as_file](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_email_as_file)):
```python
$file = $api->getEmailAsFile(
    new GetEmailAsFileRequest(
        "file.eml", //File name on the Storage
        "Msg",  //desired format
        "First Storage",    //The Storage name
        "folder/on/storage" //File location on the Storage
    ));
$fileContent = $file->fread($file->getSize());
```

To convert an email message file from disk to desired format, use [convert_email](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#convert_email):
```python
$convertedFile = self::getApi()->convertEmail(
    new ConvertEmailRequest("Msg", "file/on/disk"));
$fileContent = $convertedFile->fread($convertedFile->getSize());
```