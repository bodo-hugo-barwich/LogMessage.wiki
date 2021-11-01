   [Home](liblog-module)    |    [Trees](module-tree)    |
[Indices](identifier-index)    |    [Help](help)    |  | LogMessage  
---  
[Module liblog](liblog-module) :: Class LogMessage  |  | [[hide
private](javascript:void\(0\);)]  
---  
[[frames](frames)] | [no frames](liblog.LogMessage-class)]  
  
# Class LogMessage

[source code](liblog-pysrc#LogMessage)

    
    
    object --+
             |
            **LogMessage**
    

* * *

This is a Class to manage accumulative Log and Error strings and the numeric
Error Code and return them as single String

It offers Methods to progressively add Messages to the Log or Error Registry

The Error Code is accumulative since it keeps only the Highest Value.

It publishes the complete merged Message as Properties

* * *

See Also:

     [LogMessage.report](liblog.LogMessage-class#report), [LogMessage.error](liblog.LogMessage-class#error), [LogMessage.code](liblog.LogMessage-class#code)

| Instance Methods | [hide private]  
---|---  
  |  | [__init__](liblog.LogMessage-class#__init__)(self,
logmessage=`'````'`, errormessage=`'````'`, errorcode=0)  
A LogMessage Object can be instanciated providing initial Report Message,
Error Message and Error Code |  [source code](liblog-
pysrc#LogMessage.__init__)  
---|---  
  |  | __del__(self)  
On Destruction the Lists of strings will be freed |  [source code](liblog-
pysrc#LogMessage.__del__)  
---|---  
  |  | [addReport](liblog.LogMessage-class#addReport)(self, message)  
Adds a Message to the Report String |  [source code](liblog-
pysrc#LogMessage.addReport)  
---|---  
  |  | [addError](liblog.LogMessage-class#addError)(self, message,
code=0)  
Adds an Error Message and an Error Code. Errors are treated in an accumulative
way that means that the Error Code is only overwritten by an higher Error Code
as described in [LogMessage.addErrorCode](liblog.LogMessage-
class#addErrorCode) |  [source code](liblog-
pysrc#LogMessage.addError)  
---|---  
  |  | [setReport](liblog.LogMessage-class#setReport)(self,
message=`'````'`)  
This Method sets by Replacement the [LogMessage.report](liblog.LogMessage-
class#report) string |  [source code](liblog-
pysrc#LogMessage.setReport)  
---|---  
  |  | [setError](liblog.LogMessage-class#setError)(self,
message=`'````'`, code=None)  
This Method sets by Replacement the [LogMessage.error](liblog.LogMessage-
class#error) string and sets and replaces the
[LogMessage.code](liblog.LogMessage-class#code) Error Code |  [source
code](liblog-pysrc#LogMessage.setError)  
---|---  
  |  | [addErrorCode](liblog.LogMessage-class#addErrorCode)(self, code)  
This will keep the Highest added Error Code in the Attribute LogMessage.code |
[source code](liblog-pysrc#LogMessage.addErrorCode)  
---|---  
  |  | [setErrorCode](liblog.LogMessage-class#setErrorCode)(self, code=0)  
This will overwrite the existing Error Code with the new Error Code |  [source
code](liblog-pysrc#LogMessage.setErrorCode)  
---|---  
  |  | clear(self)  
Resets the [LogMessage.report](liblog.LogMessage-class#report),
[LogMessage.error](liblog.LogMessage-class#error) and
[LogMessage.code](liblog.LogMessage-class#code) Property It empties the
Lists and resets the Output Buffer. |  [source code](liblog-
pysrc#LogMessage.clear)  
---|---  
list[string] |  | [getReportArray](liblog.LogMessage-
class#getReportArray)(self)  
Returns: The Report Messages as List of Strings |  [source code](liblog-
pysrc#LogMessage.getReportArray)  
---|---  
list[string] |  | [getErrorArray](liblog.LogMessage-
class#getErrorArray)(self)  
Returns: The Error Messages as List of Strings |  [source code](liblog-
pysrc#LogMessage.getErrorArray)  
---|---  
string |  | [getReportString](liblog.LogMessage-
class#getReportString)(self)  
LogMessage.report Attribute which represents All Report Messages |  [source
code](liblog-pysrc#LogMessage.getReportString)  
---|---  
string |  | [getErrorString](liblog.LogMessage-
class#getErrorString)(self)  
LogMessage.error Attribute which represents All Error Messages |  [source
code](liblog-pysrc#LogMessage.getErrorString)  
---|---  
integer |  | [getErrorCode](liblog.LogMessage-class#getErrorCode)(self)  
LogMessage.code Attribute which represents the Highest Error Code |  [source
code](liblog-pysrc#LogMessage.getErrorCode)  
---|---  
  
**Inherited from`object`**: `__delattr__`, `__format__`, `__getattribute__`,
`__hash__`, `__new__`, `__reduce__`, `__reduce_ex__`, `__repr__`,
`__setattr__`, `__sizeof__`, `__str__`, `__subclasshook__`  
  
| Properties | [hide private]  
---|---  
string |  [report](liblog.LogMessage-class#report)  
LogMessage.report Attribute which represents All Report Messages  
string |  [error](liblog.LogMessage-class#error)  
LogMessage.error Attribute which represents All Error Messages  
integer |  [code](liblog.LogMessage-class#code)  
LogMessage.code Attribute which represents the Highest Error Code  
  
**Inherited from`object`**: `__class__`  
  
| Method Details | [hide private]  
---|---  
  
|

### __init__(self, logmessage=`'````'`, errormessage=`'````'`, errorcode=0)  
_(Constructor)_

| [source code](liblog-pysrc#LogMessage.__init__)  
---|---  
A LogMessage Object can be instanciated providing initial Report Message,
Error Message and Error Code

Parameters:

    

  * **`logmessage`** (string) - A string Message that will be stored as [LogMessage.report](liblog.LogMessage-class#report) string Property
  * **`errormessage`** (string) - A string Message that will be stored as [LogMessage.error](liblog.LogMessage-class#error) string Property
  * **`errorcode`** (integer) - A whole Number that will be stored single [LogMessage.code](liblog.LogMessage-class#code) numeric Property

Overrides: object.__init__

See Also:

     [LogMessage.report](liblog.LogMessage-class#report), [LogMessage.error](liblog.LogMessage-class#error), [LogMessage.code](liblog.LogMessage-class#code)  
  
|

### addReport(self, message)

| [source code](liblog-pysrc#LogMessage.addReport)  
---|---  
Adds a Message to the Report String

Parameters:

    

  * **`message`** (string) - A String that will be added to the LogMessage.report string Property

**See Also:** [LogMessage.report](liblog.LogMessage-class#report)  
  
|

### addError(self, message, code=0)

| [source code](liblog-pysrc#LogMessage.addError)  
---|---  
Adds an Error Message and an Error Code. Errors are treated in an accumulative
way that means that the Error Code is only overwritten by an higher Error Code
as described in [LogMessage.addErrorCode](liblog.LogMessage-
class#addErrorCode)

Parameters:

    

  * **`message`** (string) - The Message to be added to the [LogMessage.error](liblog.LogMessage-class#error) Property
  * **`code`** (integer) - The Error Code to be added

**See Also:** [LogMessage.addErrorCode](liblog.LogMessage-
class#addErrorCode)  
  
|

### setReport(self, message=`'````'`)

| [source code](liblog-pysrc#LogMessage.setReport)  
---|---  
This Method sets by Replacement the [LogMessage.report](liblog.LogMessage-
class#report) string

Parameters:

    

  * **`message`** (string) - The Message string thet replaces the former Report Message string

  
  
|

### setError(self, message=`'````'`, code=None)

| [source code](liblog-pysrc#LogMessage.setError)  
---|---  
This Method sets by Replacement the [LogMessage.error](liblog.LogMessage-
class#error) string and sets and replaces the
[LogMessage.code](liblog.LogMessage-class#code) Error Code

Parameters:

    

  * **`message`** (string) - The Message string that replaces former the former Error Message String
  * **`code`** (integer) - The Error Code that replaces the former Error Code

  
  
|

### addErrorCode(self, code)

| [source code](liblog-pysrc#LogMessage.addErrorCode)  
---|---  
This will keep the Highest added Error Code in the Attribute LogMessage.code

Parameters:

    

  * **`code`** (integer) - The Error Code to be added

  
  
|

### setErrorCode(self, code=0)

| [source code](liblog-pysrc#LogMessage.setErrorCode)  
---|---  
This will overwrite the existing Error Code with the new Error Code

Parameters:

    

  * **`code`** (integer) - The Error Code to overwrite the existing one

  
  
|

### getReportArray(self)

| [source code](liblog-pysrc#LogMessage.getReportArray)  
---|---  
  
Returns: list[string]

    The Report Messages as List of Strings  
  
|

### getErrorArray(self)

| [source code](liblog-pysrc#LogMessage.getErrorArray)  
---|---  
  
Returns: list[string]

    The Error Messages as List of Strings  
  
|

### getReportString(self)

| [source code](liblog-pysrc#LogMessage.getReportString)  
---|---  
LogMessage.report Attribute which represents All Report Messages

Returns: string

    All Report Messages as single String joined each Message in a new Line  
  
|

### getErrorString(self)

| [source code](liblog-pysrc#LogMessage.getErrorString)  
---|---  
LogMessage.error Attribute which represents All Error Messages

Returns: string

    All Error Messages as single String joined each Massage in a new Line  
  
|

### getErrorCode(self)

| [source code](liblog-pysrc#LogMessage.getErrorCode)  
---|---  
LogMessage.code Attribute which represents the Highest Error Code

Returns: integer

    The Highest recorded Error Code  
  
  
| Property Details | [hide private]  
---|---  
  
### report

LogMessage.report Attribute which represents All Report Messages

Get Method:

    [getReportString](liblog.LogMessage-class#getReportString)(self) \- LogMessage.report Attribute which represents All Report Messages 
Set Method:

    [setReport](liblog.LogMessage-class#setReport)(self, message=`'````'`) \- This Method sets by Replacement the [LogMessage.report](liblog.LogMessage-class#report) string 
Type:

    string  
---  
  
### error

LogMessage.error Attribute which represents All Error Messages

Get Method:

    [getErrorString](liblog.LogMessage-class#getErrorString)(self) \- LogMessage.error Attribute which represents All Error Messages 
Set Method:

    [setError](liblog.LogMessage-class#setError)(self, message=`'````'`, code=None) \- This Method sets by Replacement the [LogMessage.error](liblog.LogMessage-class#error) string and sets and replaces the [LogMessage.code](liblog.LogMessage-class#code) Error Code 
Type:

    string  
---  
  
### code

LogMessage.code Attribute which represents the Highest Error Code

Get Method:

    [getErrorCode](liblog.LogMessage-class#getErrorCode)(self) \- LogMessage.code Attribute which represents the Highest Error Code 
Set Method:

    [setErrorCode](liblog.LogMessage-class#setErrorCode)(self, code=0) \- This will overwrite the existing Error Code with the new Error Code 
Type:

    integer  
---  
  
  
   [Home](liblog-module)    |    [Trees](module-tree)    |
[Indices](identifier-index)    |    [Help](help)    |  | LogMessage  
---  
Generated by Epydoc 3.0.1 on Thu Nov 1 22:12:58 2018  |
<http://epydoc.sourceforge.net>  
---|---

