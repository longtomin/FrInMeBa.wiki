Welcome to the FrInMeBa wiki!

# Target of the Project
This webserivce shoudl be the backend for a messenger communicating to smarphones.

# Development
This is a Maven Project developed in Eclipse.

# Main topics
The Database is a mysql database on the same server where the tomcat is running.
The schema of the database is described in 2015_Apr_08_DatabaseSchema.pdf. The main topic was, to seperate the content of messages from the usage of the messages.

# Restful Webservice
The Project is a restful webservice. It means it is stateless. For every request you send to the server the user and password of the user is needed. If the request was answered, the server forgets everything. No session is created for a user. This gives the option, to run mutlipe tomcat server behind a loadbalancer, but keep the database in a close contact, this will be then the bottleneck.