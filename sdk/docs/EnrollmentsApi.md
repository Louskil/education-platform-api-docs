# swagger_client.EnrollmentsApi

All URIs are relative to *https://api.education-platform.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**courses_course_id_students_get**](EnrollmentsApi.md#courses_course_id_students_get) | **GET** /courses/{courseId}/students | Отримати студентів, записаних на курс
[**students_student_id_courses_course_id_post**](EnrollmentsApi.md#students_student_id_courses_course_id_post) | **POST** /students/{studentId}/courses/{courseId} | Записати студента на курс

# **courses_course_id_students_get**
> list[Student] courses_course_id_students_get(course_id)

Отримати студентів, записаних на курс

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.EnrollmentsApi(swagger_client.ApiClient(configuration))
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Отримати студентів, записаних на курс
    api_response = api_instance.courses_course_id_students_get(course_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling EnrollmentsApi->courses_course_id_students_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **course_id** | [**str**](.md)|  | 

### Return type

[**list[Student]**](Student.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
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
api_instance = swagger_client.EnrollmentsApi(swagger_client.ApiClient(configuration))
student_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Записати студента на курс
    api_instance.students_student_id_courses_course_id_post(student_id, course_id)
except ApiException as e:
    print("Exception when calling EnrollmentsApi->students_student_id_courses_course_id_post: %s\n" % e)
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

