This module parses all annotations used in the project and prepares them for execution by the Framework.
They are parsed and put in three configuration files:
*     Config/router.conf
*     Config/requestType.conf
*     Config/authorize.conf

Every annotation is defined by its "path".

Path consists of Area (if used), Controller, Action.

***

### Supported Annotations:
@POST – the method can be called only on POST

@PUT – the method can be called only on PUT

@DELETE – the method can be called only on DELETE

@GET – can be omitted. If declared or not, the method is called only on GET

@Route(“route/here”) – declares the route action is called upon

@Authorize – the method is not called if the user is not logged in

@Admin – the method is not called if the user is not logged and is not administrator


### Example
>      /**
>      * @return View  
>      * @@Authorize  
>      * @@Route(profile/profile/init)  
>      */  
>     public function profile(){}