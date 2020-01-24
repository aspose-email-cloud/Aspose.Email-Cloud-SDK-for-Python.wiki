There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([create_calendar](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#create_calendar)):

```python
name = str(uuid.uuid4())+ '.ics'
start_date = (
    start_date_param if start_date_param is not None
    else datetime.today() + timedelta(days=1))
end_date = start_date + timedelta(hours=1)
request = requests.CreateCalendarRequest(
    name,
    models.HierarchicalObjectRequest(
        models.HierarchicalObject('CALENDAR', internal_properties=[
            models.PrimitiveObject(name="LOCATION", value="location"),
            models.PrimitiveObject("STARTDATE", None, start_date.isoformat()),
            models.PrimitiveObject("ENDDATE", None, end_date.isoformat()),
            models.HierarchicalObject("ORGANIZER", None, internal_properties=[
                models.PrimitiveObject("ADDRESS", value="organizer@am.ru"),
                models.PrimitiveObject("DISPLAYNAME", value="Piu Man")
            ]),
            models.HierarchicalObject("ATTENDEES", internal_properties=[
                models.IndexedHierarchicalObject("ATTENDEE", index=0, internal_properties=[
                    models.PrimitiveObject("ADDRESS", value="attendee@am.ru"),
                    models.PrimitiveObject("DISPLAYNAME", value="Attendee Name")
                ])
            ])
        ]),
    models.StorageFolderLocation(storage, folder)
))
email_api.create_calendar(request)
```
### Model API
And second way is **Model API**, where files are represented using models.

#### Operate iCalendar using Model API
iCalendar Model API supports:
- Get iCalendar file from Storage as CalendarDto ([get_calendar_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_calendar_model))
- Save CalendarDto to file on Storage ([save_calendar_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#save_calendar_model))
- Get list of iCalendar files from Storage folder ([get_calendar_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_calendar_model_list))
- Get iCalendar file from Storage as AlternateView ([get_calendar_model_as_alternate](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_calendar_model_as_alternate))
- Convert CalendarDto to AlternateView ([convert_calendar_model_to_alternate](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#convert_calendar_model_to_alternate))

See examples below:
First, we can create [**CalendarDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/CalendarDto.md) object:

```python
calendar = models.CalendarDto()
calendar.attendees = [models.MailAddress('Attendee Name', 'attendee@aspose.com', 'Accepted')]
calendar.description = 'Some description'
calendar.summary = 'Some summary'
calendar.organizer = models.MailAddress('Organizer Name', 'organizer@aspose.com', 'Accepted')
calendar.start_date = datetime.today() + timedelta(days=1)
calendar.end_date = calendar.start_date + timedelta(hours=1)
calendar.location = 'Some location'
```
This model could be saved as an .ics file:
```python
folder_location = models.StorageFolderLocation(storage, folder)
calendar_file = str(uuid.uuid4()) + '.ics'
email_api.save_calendar_model(
    requests.SaveCalendarModelRequest(
        calendar_file,
        models.StorageModelRqOfCalendarDto(calendar, folder_location)))
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/AlternateView.md):
```python
alternate = email_api.convert_calendar_model_to_alternate(
    requests.ConvertCalendarModelToAlternateRequest(
        models.CalendarDtoAlternateRq(calendar, 'Create')))
```
This AlternateView can be added to [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailDto.md) object, which is also a part of Model API:
#### Operate Email using Model API
Email Model API supports:
- Get email document (EML/MHT/MSG/HTML) from storage as EmailDto ([get_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_email_model))
- Save EmailDto to file on storage, using one of supported formats ([save_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#save_email_model))
- Get list of email documents from Storage folder ([get_email_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_email_model_list))
- Send email using built-in client ([send_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#send_email_model))
- Add an email to specified folder in email account ([append_email_model_message](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#append_email_model_message))
- Fetch message from email account ([fetch_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#fetch_email_model))
- Get messages from email account folder ([list_email_models](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#list_email_models))

Create [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailDto.md) object with [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/AlternateView.md) from previous example:
```python
email = models.EmailDto(
    alternate_views=[alternate],
    # 'from' is reserved, so from field is named '_from':
    _from=models.MailAddress('From Name', 'organizer@aspose.com'),
    to=[models.MailAddress('To Name', 'attendee@aspose.com')],
    subject='Some subject',
    body='Some body')
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```python
email_file = str(uuid.uuid4())+ '.eml'
email_api.save_email_model(
    requests.SaveEmailModelRequest(
        'Eml', email_file,
        models.StorageModelRqOfEmailDto(email, folder_location)))
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```python
# First, if there is no email client account configuration on storage:
# Create an IMAP account
imap_file = str(uuid.uuid4())+ '.account'
email_api.save_mail_account(
    requests.SaveMailAccountRequest(
        models.SaveEmailAccountRequest(
            'imap.aspose.com', 993, 'organizer@aspose.com', 'Auto', 'IMAP', 'IMAP account',
            models.StorageFileLocation(storage, folder, imap_file),
            'OrganizerPassword')))
# Create a SMTP account
smtp_file = str(uuid.uuid4())+ '.account'
email_api.save_mail_account(
    requests.SaveMailAccountRequest(
        models.SaveEmailAccountRequest(
            'smtp.aspose.com', 465, 'organizer@aspose.com', 'Auto', 'SMTP', 'SMTP account',
            models.StorageFileLocation(storage, folder, smtp_file),
            'OrganizerPassword')))

# Then, send the email
email_api.send_email_model(
    requests.SendEmailModelRequest(
        models.SendEmailModelRq(imap_file, smtp_file, folder_location, email)))
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) ([get_contact_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_contact_model))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) to Storage ([save_contact_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#save_contact_model))
- Get list of VCard files from Storage folder ([get_contact_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_contact_model_list))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) ([ai_bcr_parse_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_bcr_parse_model))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md):
```python
    contact = models.ContactDto(
        gender='Male',
        surname='Thomas',
        given_name='Alex',
        email_addresses=[
            models.EmailAddress(
                models.EnumWithCustomOfEmailAddressCategory('Work'),
                'Alex Thomas', True, address='alex.thomas@work.com')],
        phone_numbers=[
            models.PhoneNumber(
                models.EnumWithCustomOfPhoneNumberCategory('Work'),
                '+49211424721', True)])
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `value` and `description`. `description` field is used only if `value` is `"Custom"`. For example, if you want to create a phone number with the category `"For friends"`:

```python
number.category = models.EnumWithCustomOfPhoneNumberCategory('Custom', 'For friends')
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) to the storage:

```python
contact_file = str(uuid.uuid4())+ '.vcf'
email_api.save_contact_model(
    requests.SaveContactModelRequest(
        'VCard', contact_file,
        models.StorageModelRqOfContactDto(
            contact,
            models.StorageFolderLocation(storage, folder))))
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md):
```python
image_data = None
with open(image_file_path, 'rb') as f:
    filedata = f.read()
    image_data = str(base64.b64encode(filedata), 'utf-8')
result = email_api.ai_bcr_parse_model(requests.AiBcrParseModelRequest(
    models.AiBcrBase64Rq(images=[models.AiBcrBase64Image(True, image_data)])))
first_vcard = result.value[0]
print(first_vcard.display_name)
```