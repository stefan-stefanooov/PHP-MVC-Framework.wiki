**The Router system:**
* reads the request
* creates a new instance of the correct Controller 
* Executes the proper action with correct parameters

The Framework supports Areas.
The default routing system works as follows:
`controller/action/parameter1/parameter2`

Custom routes (added using Annotations) have higher priority.