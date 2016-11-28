The simple Event class allows to create events that can be fired by a subscriber or listener, in this case we simplified it so you can create an event inside the `app/config/events.php` or in a controller or model.
Here an example.

    //config.php

    use system\core\Event;

    Event::create('mail.event', function($args = array()) {
        mail($args[0],$args[1],$args[2]);
    });

After the event is created you can fire or execute the event inside a controller or model

    // Controller Main.php
    function index(){
    \system\core\Event::trigger('mail.event',['admin@prestomvc.geo','Admin Message','Hello you received an email from admin']);
    }
