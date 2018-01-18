# Endpoint Testing
### API Test cases
Since, REST framework includes the several test case classes, that mirror the existing Django test case classes, we use APIClient for testing our endpoints.

### Module: Communication
#### Class: `BranchTests`
#### Method: `test_create_branch`
The response variable takes url and data as parameters in JSON format.
We test by asserting HTTP_201_CREATED message, Object count and Object get filter.

#### Class: `ListServiceTests`
#### Method: `test_create_listservice`
Similar actions as for `test_create_branch`.

#### Class: `BusinessOutflowTests`
#### Method: `test_create_businessoutflow`
Similar actions as for `test_create_branch`