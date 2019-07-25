Doccano relies on Django [REST framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) ([permissions.py](https://github.com/encode/django-rest-framework/blob/master/rest_framework/permissions.py)) and also extend them [permissions.py](https://github.com/chakki-works/doccano/blob/master/app/api/permissions.py) to perform user authorization. This is explained in a later section titled [Authorization in Doccano](#authorization-in-Doccano)

The following table represents the proposed roles and their access to the views in Doccano.

Views(V) are represented by the rows and Roles(R) by the columns.

*Not currently available but can be added.

V ↓ / R → | Global Admin  | Annotator | Annotation Approver
------- |  ---------| ------- |  ---------:
[Me](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L27)| x | x| x
[Features](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L35)| x |x|x
[ProjectList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L44)| x |x|x 
[ProjectDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L56)| x|x|x
[StatisticsAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L63)| x|x|x
[ApproveLabelsAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L99)| x | |x
[LabelList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L110)| x|x|x
[LabelDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L124)| x|x|x
[DocumentList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L131) | x|x|x
[DocumentDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L131)| x|x|x
[AnnotationList](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L162) | x|x|x
[AnnotationDetail](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L187)| x|x|x
[TextUploadAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L203) | x|
[CloudUploadAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L242)|  x|
[TextDownloadAPI](https://github.com/CatalystCode/doccano/blob/master/app/api/views.py#L293) | x|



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



## Proposed Design

![Roles](https://github.com/rbinrais/doccano/blob/master/docs/roles.png?raw=true)





