# swagger_client.CoursesApi

All URIs are relative to *https://api.education-platform.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**courses_course_id_delete**](CoursesApi.md#courses_course_id_delete) | **DELETE** /courses/{courseId} | Видалити курс
[**courses_course_id_get**](CoursesApi.md#courses_course_id_get) | **GET** /courses/{courseId} | Отримати курс за ID
[**courses_course_id_put**](CoursesApi.md#courses_course_id_put) | **PUT** /courses/{courseId} | Оновити курс
[**courses_course_id_students_get**](CoursesApi.md#courses_course_id_students_get) | **GET** /courses/{courseId}/students | Отримати студентів, записаних на курс
[**courses_get**](CoursesApi.md#courses_get) | **GET** /courses | Отримати список всіх курсів
[**courses_post**](CoursesApi.md#courses_post) | **POST** /courses | Створити новий курс

# **courses_course_id_delete**
> courses_course_id_delete(course_id)

Видалити курс

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.CoursesApi(swagger_client.ApiClient(configuration))
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Видалити курс
    api_instance.courses_course_id_delete(course_id)
except ApiException as e:
    print("Exception when calling CoursesApi->courses_course_id_delete: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **course_id** | [**str**](.md)|  | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **courses_course_id_get**
> Course courses_course_id_get(course_id)

Отримати курс за ID

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.CoursesApi(swagger_client.ApiClient(configuration))
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | Унікальний ідентифікатор курсу

try:
    # Отримати курс за ID
    api_response = api_instance.courses_course_id_get(course_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling CoursesApi->courses_course_id_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **course_id** | [**str**](.md)| Унікальний ідентифікатор курсу | 

### Return type

[**Course**](Course.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **courses_course_id_put**
> Course courses_course_id_put(body, course_id)

Оновити курс

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.CoursesApi(swagger_client.ApiClient(configuration))
body = swagger_client.CourseInput() # CourseInput | 
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Оновити курс
    api_response = api_instance.courses_course_id_put(body, course_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling CoursesApi->courses_course_id_put: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**CourseInput**](CourseInput.md)|  | 
 **course_id** | [**str**](.md)|  | 

### Return type

[**Course**](Course.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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
api_instance = swagger_client.CoursesApi(swagger_client.ApiClient(configuration))
course_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # str | 

try:
    # Отримати студентів, записаних на курс
    api_response = api_instance.courses_course_id_students_get(course_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling CoursesApi->courses_course_id_students_get: %s\n" % e)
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

# **courses_get**
> InlineResponse200 courses_get(page=page, limit=limit, instructor=instructor)

Отримати список всіх курсів

Повертає список курсів з підтримкою пагінації

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.CoursesApi(swagger_client.ApiClient(configuration))
page = 1 # int | Номер сторінки (optional) (default to 1)
limit = 10 # int | Кількість курсів на сторінці (optional) (default to 10)
instructor = 'instructor_example' # str | Фільтрація за викладачем (optional)

try:
    # Отримати список всіх курсів
    api_response = api_instance.courses_get(page=page, limit=limit, instructor=instructor)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling CoursesApi->courses_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Номер сторінки | [optional] [default to 1]
 **limit** | **int**| Кількість курсів на сторінці | [optional] [default to 10]
 **instructor** | **str**| Фільтрація за викладачем | [optional] 

### Return type

[**InlineResponse200**](InlineResponse200.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **courses_post**
> Course courses_post(body)

Створити новий курс

Доступно тільки для адміністраторів

### Example
```python
from __future__ import print_function
import time
import swagger_client
from swagger_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = swagger_client.CoursesApi(swagger_client.ApiClient(configuration))
body = swagger_client.CourseInput() # CourseInput | 

try:
    # Створити новий курс
    api_response = api_instance.courses_post(body)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling CoursesApi->courses_post: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**CourseInput**](CourseInput.md)|  | 

### Return type

[**Course**](Course.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

