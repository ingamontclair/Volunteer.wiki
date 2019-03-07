**Running the web interface locally**

Pull all of the code from GitHub link to a new project.
Use the following instruction to restore a database from dump file: 

	./mongorestore -d weatherData /d/dump/weatherData
 where _weatherData_ is a database name and _/d/dump/weatherData_ is a path for data extraction for your convenience. In case, if you need to make a database dump, use the following instruction: 

	./mongodump -d weatherData  -o <directory_backup> 

You can choose your path for the directory.
Run terminal window on your frontend folder and use the following sequence of the instructions to build and run the project:

		ng build
		node server

Go to localhost:3000 in your browser and use the application. 

