The project contains build-in classes to facilitate using the Observer pattern.

Subjects can be created by inheriting from the _Subject_ class, located in Network/Subject.
Use the _subscribe(observer)_ method to append an observer to the list of subscribers. You can remove observer from that list, by calling the _unsubscribe(observer)_ method.
Use the _notify(updated_component)_ method to notify every subscriber by sending a reference to the updated component.

Observers can be created by inheriting from the _Observer_ class, located in View/GUI/Observer. You can use the _oberved_subject_ attribute to get access to the observed subject. Overwrite the _update()_ method to handle updates.

Keep in mind to unsubscribe before destroying windows to avoid errors.