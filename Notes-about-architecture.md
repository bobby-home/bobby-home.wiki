## Models or services?
As you can see some of my models do more than writing/reading the database. I was thinking "hey, this is bad" and I tried to apply another architecture component, some kind of service layer to do the business logic inside.

Let me take a concrete example. When the alarm status changes for a device the system needs to send a mqtt message. This implies to things:
- change the running database value.
- send mqtt message.

So, I created a function to do so. And the nightmare came! First of all, I was loosing the benefit of the admin, when I was updating the status via the admin, the mqtt message wasn't send. Secondly, Django provides some very useful classes to improve your life, for example the `UpdateView`. If I try to save the form by myself, I loose a lot of benefits of the framework, and even worst I have to fight against it. 
- `UpdateView` extends `BaseUpdateView` which extends `ModelFormMixin` which **saves** the form when we call `form_valid`. So I would have to override this method to remove this save. But then I have also to retrieve the data from the form...
