A Separate Templating Engine is Used which parse the design html file.
At the heart of MVC is separation of concerns, and nowhere in our framework is that more important than between the view and the controller. Typically, when one thinks about the front end (or client side) of an application, they think of HTML, CSS, and JavaScript. Throw in server-side interaction, and an unavoidable portion of PHP enters the picture. 

Template parsing in framework remains a good exercise in the kind of analytical thinking.

**Example : **
```
{if $name && $address}
    name: {echo $name}
    address: {echo $address}
{/if}
{elseif $name}
    name: {echo $name}
{/elseif}
{else}
    no name or address
{/else}
```