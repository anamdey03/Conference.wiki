# Speakers

### Get All Speakers 
	http://localhost:8089/api/v1/speakers
	Method - GET
	
### Get Speaker by Id
	http://localhost:8089/api/v1/speakers/{id}
	Method - GET
	
### Add a new Speaker
	http://localhost:8089/api/v1/speakers
	Method - POST
	Request Body - {
		"first_name": "Anamitra",
		"last_name": "Dey",
		"title": "Senior Developer",
		"company": "Software",
		"speaker_bio": "NA",
		"speaker_photo": null
	}

### Update a Speaker
	http://localhost:8089/api/v1/sessions/{id}
	Method - PUT
	Request Body - {
		"first_name": "Anamitra",
		"last_name": "Dey",
		"title": "Architect",
		"company": "Software",
		"speaker_bio": "NA",
		"speaker_photo": null
	}

### Delete a Speaker
	http://localhost:8089/api/v1/speakers/{id}
	Method - DELETE
	

# Sessions

### Get All Sessions
	http://localhost:8089/api/v1/sessions
	Method - GET
	
### Get Session by Id
	http://localhost:8089/api/v1/sessions/{id}
	Method - GET
	
### Add a new Session
	http://localhost:8089/api/v1/sessions
	Method - POST
	Request Body - {
		"session_name": "Spring Boot",
		"session_description": "Basics of Spring Boot",
		"session_length": 60,
		"speakers": [
			{
				"speaker_id": {speaker_id}
			}
		]
	}
	
### Update a Session
	http://localhost:8089/api/v1/sessions/{id}
	Method - PUT
	Request Body - {
		"session_name": "Spring Boot",
		"session_description": "Basics of Spring & Spring Boot",
		"session_length": 60,
		"speakers": [
			{
				"speaker_id": 41
			}
		]
	}
	
### Delete a Session
	http://localhost:8089/api/v1/sessions/{id}
	Method - Delete
