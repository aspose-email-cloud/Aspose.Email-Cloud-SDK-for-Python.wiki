There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([create_calendar](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#create_calendar)):

```python
$startDate = $startDate == null ? new DateTime() : $startDate;
$endDate = $startDate->add(new DateInterval("PT1H"));
$fileName = uniqid() . ".ics";
$api->createCalendar(new CreateCalendarRequest(
    $fileName,
    new HierarchicalObjectRequest(
        new HierarchicalObject("CALENDAR", null, array(
            new PrimitiveObject("LOCATION", null, "location"),
            new PrimitiveObject("STARTDATE", null, $startDate->format(DateTime::ATOM)),
            new PrimitiveObject("ENDDATE", null, $endDate->format(DateTime::ATOM)),
            new HierarchicalObject("ORGANIZER", null, array(
                new PrimitiveObject("ADDRESS", null, "organizer@am.ru"),
                new PrimitiveObject("DISPLAYNAME", null, "Organizer Man"))),
            new HierarchicalObject("ATTENDEES", null, array(
                new IndexedHierarchicalObject("ATTENDEE", null, 0, array(
                    new PrimitiveObject("ADDRESS", null, "attendee@am.ru"),
                    new PrimitiveObject("DISPLAYNAME", null, "Attendee Man"))))))),
        new StorageFolderLocation(self::$storage, self::$folder))));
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
$calendar = (new CalendarDto())
    ->setAttendees(array(new MailAddress("Attendee Name", "attendee@aspose.com", "Accepted")))
    ->setDescription("Some description")
    ->setSummary("Some summary")
    ->setOrganizer(new MailAddress("Organizer Name", "organizer@aspose.com", "Accepted"))
    ->setStartDate(new DateTime())
    ->setEndDate((new DateTime())->add(new DateInterval("PT1H")))
    ->setLocation("Some location");
```
This model could be saved as an .ics file:
```python
$folderLocation = new StorageFolderLocation($storage, $folder);
$calendarFile = uniqid() . ".ics";
$api->saveCalendarModel(
    new SaveCalendarModelRequest(
        $calendarFile,
        new StorageModelRqOfCalendarDto($calendar, $folderLocation)));
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/AlternateView.md):
```python
$alternate = $api->convertCalendarModelToAlternate(
    new ConvertCalendarModelToAlternateRequest(
        new CalendarDtoAlternateRq($calendar, "Create")));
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
$email = (new EmailDto())
    ->setAlternateViews(array($alternate))
    ->setFrom(new MailAddress("Organizer Name", "organizer@aspose.com"))
    ->setTo(array(new MailAddress("Attendee Name", "attendee@aspose.com")))
    ->setSubject("Some subject")
    ->setBody("Some body");
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```python
$emailFile = uniqid() . ".eml";
$api->saveEmailModel(
    new SaveEmailModelRequest(
        "Eml", $emailFile,
        new StorageModelRqOfEmailDto($email, $folderLocation)));
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```python
//First, if there is no email client account configuration on storage:
//Create an IMAP account
$imapFile = uniqid() . ".account";
$api->saveMailAccount(
    new SaveMailAccountRequest(
        new SaveEmailAccountRequest(
            "imap.aspose.com", 993, "organizer@aspose.com", "Auto", "IMAP", "IMAP account",
            new StorageFileLocation($storage, $folder, $imapFile),
            "OrganizerPassword")));
//Create a SMTP account
$smtpFile = uniqid() . ".account";
$api->saveMailAccount(
    new SaveMailAccountRequest(
        new SaveEmailAccountRequest(
            "smtp.aspose.com", 465, "organizer@aspose.com", "Auto", "SMTP", "SMTP account",
            new StorageFileLocation(self::$storage, self::$folder, $smtpFile),
            "OrganizerPassword")));

//Then, send the email
$api->sendEmailModel(
    new SendEmailModelRequest(
        new SendEmailModelRq(
            $imapFile, $smtpFile,
            $folderLocation, $email)));
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) ([get_contact_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_contact_model))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) to Storage ([save_contact_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#save_contact_model))
- Get list of VCard files from Storage folder ([get_contact_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#get_contact_model_list))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) ([ai_bcr_parse_model](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_bcr_parse_model))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md):
```python
$contact = (new ContactDto())
    ->setGender("Male")
    ->setSurname("Thomas")
    ->setGivenName("Alex")
    ->setEmailAddresses(array(new EmailAddress(
        new EnumWithCustomOfEmailAddressCategory("Work"),
        "Alex Thomas", true, null, "alex.thomas@work.com")))
    ->setPhoneNumbers(array(new PhoneNumber(
        new EnumWithCustomOfPhoneNumberCategory("Work"),
        "+49211424721", true)));
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `Value` and `Description`. `Description` field is used only if `Value` is `"Custom"`. For example, if you want to create a phone number with the category `"For friends"`:

```python
$number->setCategory(new EnumWithCustomOfPhoneNumberCategory("Custom", "For friends"));
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md) to the storage:

```python
$contactFile = uniqid() . ".vcf";
$api->saveContactModel(
    new SaveContactModelRequest(
        "VCard", $contactFile,
        new StorageModelRqOfContactDto(
            $contact,
            new StorageFolderLocation($storage, $folder))));
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/ContactDto.md):
```python
$content = file_get_contents($imageFilePath);
$imageBase64 = base64_encode($content);
$result = $api->aiBcrParseModel(new AiBcrParseModelRequest(
    new AiBcrBase64Rq(null, array(new AiBcrBase64Image(true, $imageBase64)))));
$firstVCard = $result->getValue()[0];
echo $firstVCard->getDisplayName();
```