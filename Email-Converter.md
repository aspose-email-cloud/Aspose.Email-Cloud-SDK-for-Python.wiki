Aspose.Email Cloud supports different Email message file formats:
- EML
- MSG
- MHTML
- HTML

Email message file can be downloaded from the Storage in any of these formats (use [get_email_as_file](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_email_as_file)):
```python
email_file = email_api.get_email_as_file(
    requests.GetEmailAsFileRequest(
        "file.eml", #File name on the Storage
        "Msg",  #desired format
        "First Storage",    #The Storage name
        "folder/on/storage" #File location on the Storage
    ))
with open(email_file, 'r') as f:
    filedata = f.read()
    # ...
```

To convert an email message file from disk to desired format, use [convert_email](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#convert_email):
```python
email_file = email_api.convert_email(
    requests.ConvertEmailRequest('Msg', 'file/on/disk'))
with open(email_file, 'r') as f:
    filedata = f.read()
    # ...
```