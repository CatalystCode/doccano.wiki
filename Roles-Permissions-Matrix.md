Doccano relies on Django [REST framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) ([permissions.py](https://github.com/encode/django-rest-framework/blob/master/rest_framework/permissions.py)) and also extend them [permissions.py](https://github.com/chakki-works/doccano/blob/master/app/api/permissions.py) to perform user authorization. This is explained in a later section titled [Authorization in Doccano](#authorization-in-Doccano)

The following table represents the proposed association b/w roles and permissions in Doccano. Currently, roles are not implemented so following permissions are not used during authorization of a user. 

Permissions(P) are represented by the rows and Roles(R) by the columns.

*Not currently available but can be added.

P ↓ / R → | Label Manager | Label Reviewer     | Data Manager   | Project Admin  | Annotator | Editor 
------- | ---------------- | ---------- | ---------| --------- | --------- | ---------:
Can add label  | x |  | 
Can change label  | x        | x       | 
Can delete label   | x |      | 
Can view label   | x | x      | 
Can export data*   |  |      | x
Can import data*   |  |       | x
Can add project   |  |       | | x
Can view project   |  |       | | x
Can change project   |  |       | | x
Can delete project   |  |       | |x
Can add document annotation   |  |       | ||x|x
Can view document annotation   |  |       | ||x|x
Can change document annotation   |  |       | ||x|x
Can delete document annotation   |  |       | |||x
Can add seq2seq annotation   |  |       | ||x |x
Can view seq2seq annotation   |  |       | ||x|x 
Can change seq2seq annotation   |  |       | ||x| x
Can delete seq2seq annotation   |  |       | || |x
Can add sequence annotation   |  |       | ||x |x
Can view sequence annotation   |  |       | ||x|x 
Can change sequence annotation   |  |       | ||x| x
Can delete sequence annotation   |  |       | || |x


## Authorization in Doccano

Permission | Condition 
:------- |  :----------
[IsProjectUser](https://github.com/chakki-works/doccano/blob/master/app/api/permissions.py#L8)| User has access to the project. 
[IsAdminUserAndWriteOnly](https://github.com/chakki-works/doccano/blob/master/app/api/permissions.py#L18)| Request is of type 'GET' or 'HEAD' or 'OPTIONS'. If not then user must have ```is_staff``` level access. 
[IsOwnAnnotation](https://github.com/chakki-works/doccano/blob/master/app/api/permissions.py#L33)| User has access to an annotation. 
[IsAuthenticated](https://github.com/encode/django-rest-framework/blob/master/rest_framework/permissions.py#L131) | User is authenticated. 
[IsAdminUser](https://github.com/encode/django-rest-framework/blob/master/rest_framework/permissions.py#L140) | Allows access only to admin users.
[IsAuthenticatedOrReadOnly](https://github.com/encode/django-rest-framework/blob/master/rest_framework/permissions.py#L149)| The request is authenticated as a user or is a read-only request.

Following is the list of views [views.py](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py)  in Doccano along with the authorization check(s) used. When more than one check is performed all of them need to be passed for the user to be authorized. 

View | Authorization Check(s) 
:------- |  :----------
[Me](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L27)| IsAuthenticated
[Features](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L35)| IsAuthenticated
[ProjectList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L44)| IsAuthenticated, IsAdminUserAndWriteOnly
[ProjectDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L56)| IsAuthenticated, IsProjectUser, IsAdminUserAndWriteOnly
[StatisticsAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L63)| IsAuthenticated, IsAdminUserAndWriteOnly
[ApproveLabelsAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L99)| IsAuthenticated, IsProjectUser, IsAdminUser
[LabelList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L110)| IsAuthenticated, IsProjectUser, IsAdminUserAndWriteOnly
[LabelDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L124)| IsAuthenticated, IsProjectUser, IsAdminUserAndWriteOnly
[DocumentList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L131) | IsAuthenticated, IsProjectUser, IsAdminUserAndWriteOnly
[DocumentDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L131)| IsAuthenticated, IsProjectUser, IsAdminUserAndWriteOnly
[AnnotationList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L162) | IsAuthenticated, IsProjectUser
[AnnotationDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L187)| IsAuthenticated, IsProjectUser, IsOwnAnnotation
[TextUploadAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L203) | IsAuthenticated, IsProjectUser, IsAdminUser
[CloudUploadAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L242)|  IsAuthenticated, IsProjectUser, IsAdminUser
[TextDownloadAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L293) | IsAuthenticated, IsProjectUser, IsAdminUser










