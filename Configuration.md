A framework that is easy to conﬁgure standard format for storing, and method for retrieving, conﬁguration variables stored in configuration folder in application directory

**Why INI?**
The INI (initialization) ﬁle format is the standard format for conﬁguration ﬁles in the Windows operating system. It is simple to change, and relatively simple to parse. Fortunately for us, PHP also comes with a handy  parse_ini_ﬁle() function that will greatly simplify the creation of our settings parser. We should try to create a parser that will allow us to use dot notation for our keys/values.

``
    database.default.type     = mysql
    database.default.host     = localhost
    database.default.username = username
    database.default.password = password
    database.default.port     = 3306
    database.default.schema   = prophpmvc
``

**Security**
INI conﬁguration ﬁles aren’t handled in the same way as PHP ﬁles, at least not in Apache. If a user tries to access an INI ﬁle, it will probably not be modiﬁed and the user could have access to sensitive conﬁguration settings such as username and passwords. so we have denied access to user by .htaccess file in directory