- created location and QR Code classes as a separate entity for encapsulation 

- using experiment controller twice. Once for the list of exps your subscribed to and one for all of the exps

- when app launches we will generate a random user name that can be later changed in settings. This user name will be shown in chat messages.

- we decided to make an interface for the 4 different types of experiment activities.

- when message is deleted keep it, but replace it's text with "[DELETED]".

- Have one experiment activity that acts as a skeleton, and then use a different fragment for conducting trials based on what type the experiment is.

- 4 different constructors for Trial class that handle each type of experiment.



