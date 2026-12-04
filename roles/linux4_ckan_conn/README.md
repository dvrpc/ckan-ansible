# linux4_ckan_conn

For connecting Linux4 internal server to our CKAN server.

This is the CKAN side - putting the public ssh key on the CKAN server so that Linux4 can access the server. There is a corresponding role in the linux4-ansible project for putting the private key on the linux4 server and then the tasks to download any database backups.
