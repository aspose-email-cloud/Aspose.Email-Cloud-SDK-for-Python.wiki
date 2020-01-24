Name API supports:
- Person's gender detection ([ai_name_genderize](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_genderize))
- Format name ([ai_name_format](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_format))
- Compare names ([ai_name_match](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_match))
- Expand name into list of possible alternatives ([ai_name_expand](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_expand))
- Complete name ([ai_name_complete](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_complete))
- Parse out a person's name from an email address ([ai_name_parse_email_address](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_parse_email_address))
- Parse name to components ([ai_name_parse](https://github.com/aspose-email-cloud/aspose-email-cloud-python/blob/master/sdk/docs/EmailApi.md#ai_name_parse))

See examples below:
- Detect a person's gender by name
```python
result = email_api.ai_name_genderize(
    requests.AiNameGenderizeRequest('John Cane'))
# the result contains a list of hypothesis about a person's gender.
# all hypothesis include score, so you can use the most scored version,
# which will be the first in a list:
print(result.value[0].gender) # prints 'Male'
```
- Format person's name using defined format
```python
result = email_api.ai_name_format(
    requests.AiNameFormatRequest(
        'Mr. John Michael Cane',
        format='%t%L%f%m'))
print(result.name) # prints 'Mr. Cane J. M.'
```
- Compare the names to find out if they belong to the same person or not
```python
first = 'John Michael Cane'
second = 'Cane J.'
result = email_api.ai_name_match(
    requests.AiNameMatchRequest(first, second))
print(result.similarity >= 0.5) # prints 'True', names look similar
```
- Expand a person's name into a list of possible alternatives
```python
name = 'Smith Bobby'
result = email_api.ai_name_expand(
    requests.AiNameExpandRequest(name))
expanded_names = list(weighted.name for weighted in result.names)
for (expanded_name in expanded_names):
    print expanded_name # prints 'Mr. Smith', 'B. Smith', etc.
```
- Get k most probable names for given starting characters

```python
prefix = 'Dav'
result = email_api.ai_name_complete(
    requests.AiNameCompleteRequest(prefix))
names = list(prefix + weighted.name for weighted in result.names)
for (name in names):
    print(name) # prints 'David', 'Dave', 'Davis', etc.
```
- Parse out a person's name from an email address

```python
address = 'john-cane@gmail.com'
result = email_api.ai_name_parse_email_address(
    requests.AiNameParseEmailAddressRequest(address))
names = (extracted.name for extracted in result.value)
extracted_values = list(functools.reduce(lambda a,b: a+b, names))
given_name = next((x for x in extracted_values if x.category == 'GivenName'))
surname = next((x for x in extracted_values if x.category == 'Surname'))
print(given_name.value) # prints 'John'
print(surname.value) # prints 'Cane'
```