Routing is what happens when an application determines which controllers and actions are executed based on the URL requested. Simply put, it is how the framework gets from http://localhost/users/list.html to the Users controller and the list() action.

**Defining Routes**
```
$router = new Framework\Router();
$router->addRoute(
    new Framework\Router\Route\Simple(array(
        "pattern" = > ":name/profile",
        "controller" = > "index",
        "action" = > "home"
    ))
); 
$router->url = "faizan/profile";
$router->dispatch();
```