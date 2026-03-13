# swagger_client.StudentsApi

All URIs are relative to *https://api.education-platform.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**students_get**](StudentsApi.md#students_get) | **GET** /students | Отримати список студентів
[**students_post**](StudentsApi.md#students_post) | **POST** /students | Створити нового студента
[**students_student_id_courses_course_id_post**](StudentsApi.md#students_student_id_courses_course_id_post) | **POST** /students/{studentId}/courses/{courseId} | Записати студента на курс
[**students_student_id_delete**](StudentsApi.md#students_student_id_delete) | **DELETE** /students/{studentId} | Видалити студента
[**students_student_id_get**](StudentsApi.md#students_student_id_get) | **GET** /students/{studentId} | Отримати студента за ID
[**students_student_id_put**](StudentsApi.md#students_student_id_put) | **PUT** /students/{studentId} | Оновити дані студента

# **students_get**
> InlineResponse2001 students_get(page=page, limit=limit)

Отримати список студентів

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.StudentsApi(swagger_client.ApiClient(configuration))
page = 1 # int |  (optional) (default to 1)
limit = 10 # int |  (optional) (default to 10)

try:
    # Отримати список студентів
    api_response = api_instance.students_get(page=page, limit=limit)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling StudentsApi->students_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 1]
 **limit** | **int**|  | [optional] [default to 10]

### Return type

[**InlineResponse2001**](InlineResponse2001.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **students_post**
> Student students_post(body)

Створити нового студента

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.StudentsApi(swagger_client.ApiClient(configuration))
body = swagger_client.StudentInput() # StudentInput | 

try:
    # Створити нового студента
    api_response = api_instance.students_post(body)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling StudentsApi->students_post: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**StudentInput**](StudentInput.md)|  | 

### Return type

[**Student**](Student.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **students_student_id_courses_course_id_post**
> students_student_id_courses_course_id_post(student_id, course_id)

Записати студента на курс

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.StudentsApi(swagger_client.ApiClient(configuration))
student_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Записати студента на курс
    api_instance.students_student_id_courses_course_id_post(student_id, course_id)
except ApiException as e:
    print("Exception when calling StudentsApi->students_student_id_courses_course_id_post: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **student_id** | [**str**](.md)|  | 
 **course_id** | [**str**](.md)|  | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **students_student_id_delete**
> students_student_id_delete(student_id)

Видалити студента

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.StudentsApi(swagger_client.ApiClient(configuration))
student_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Видалити студента
    api_instance.students_student_id_delete(student_id)
except ApiException as e:
    print("Exception when calling StudentsApi->students_student_id_delete: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **student_id** | [**str**](.md)|  | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **students_student_id_get**
> Student students_student_id_get(student_id)

Отримати студента за ID

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.StudentsApi(swagger_client.ApiClient(configuration))
student_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Отримати студента за ID
    api_response = api_instance.students_student_id_get(student_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling StudentsApi->students_student_id_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **student_id** | [**str**](.md)|  | 

### Return type

[**Student**](Student.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **students_student_id_put**
> Student students_student_id_put(body, student_id)

Оновити дані студента

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.StudentsApi(swagger_client.ApiClient(configuration))
body = swagger_client.StudentInput() # StudentInput | 
student_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Оновити дані студента
    api_response = api_instance.students_student_id_put(body, student_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling StudentsApi->students_student_id_put: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**StudentInput**](StudentInput.md)|  | 
 **student_id** | [**str**](.md)|  | 

### Return type

[**Student**](Student.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

