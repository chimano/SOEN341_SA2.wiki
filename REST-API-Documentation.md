* [Getting a single question](#getting-a-single-question) 
* [Getting a list of questions](#getting-a-list-of-questions) 
* [Saving a question in the database](#saving-a-question-in-the-database) 
* [Getting a list of answers for a question](#getting-a-list-of-answers-for-a-question)
* [Saving an answer in the database](#saving-an-answer-in-the-database)
* [Voting for an answer](#voting-for-an-answer)
* [Voting for a question](#voting-for-a-question)

# REST API Documentation

You will find all information about the REST API calls in this section.

## Getting a single question
Returns a json object of a single question.

### URL:
/api/question/:id/

### Method:
GET

### URL parameters:
#### Required Parameters:
id = Integer

### Success Response:
{ id: Integer, question_text: String, date_created: String, user_id: { username: String } }

***

## Getting a list of questions
Returns a json object of a list of questions. By default this list is sorted in descending order by date created and it limits to 10 questions at most.

### URL:
/api/question/

### Method:
GET

### URL Parameters:
#### Optional parameters:
order = {asc, desc}

limit = Integer

### Success Response:

{ question_list: [{ id: int,
                    question_text: string,
                    date_created: string,
                    user_id: {
                        username: string
                    }
                   }, ...]
}

### Sample Request:
/api/question/?limit=10&order=desc

***

## Saving a question in the database

### URL:
/api/question/

### Method:
POST

### Data Parameters:
#### Required Parameters:
question = String

### Success Response:
It saves the question in the database and it returns the id of the newly created question in the form of:
{ id: int }

***

## Getting a list of answers for a question
Returns a json object for a list of answers. By default this list is sorted in descending order by date created and it limits to 10 answers at most.

### URL:
/api/answer/

### Method:
GET

### URL Parameters:
#### Required parameters:
q_id = Integer, This is the id of the question you want the answers to

#### Optional parameters:
order = {asc, desc}

limit = Integer

### Success Response:
{ answer_list: [{ id: int,
                  answer_text: string,
                  date_created: string,
                  user_id: {
                      username: string
                  }
                }, ...]
}

### Sample Request:
/api/answer/?q_id=5&order=asc&limit=100

***

## Saving an answer in the database

### URL:
/api/answer/

### Method:
POST

### Data Parameters:
#### Required Parameters:
answer = String
q_id = Integer, This is the id of the question you want to save the answer to

### Success Response:
It saves the answer in the database and it returns the id of the newly created answer in the form of:
{ id: int }

***

## Voting for an answer

### URL:
/api/answer/vote/

### Method:
POST

### Data Parameters:
#### Required Parameters:
vote_type = "UP" or "DOWN"
a_id = Integer, This is the id of the answer you want to vote for

### Success Response:
It saves the answer in the database and it returns the id of the newly created answer in the form of:
{'sucess': 'Upvoted the answer'}

***

## Voting for a question

### URL:
/api/question/vote/

### Method:
POST

### Data Parameters:
#### Required Parameters:
vote_type = "UP" or "DOWN"
q_id = Integer, This is the id of the question you want to vote for

### Success Response:
It saves the answer in the database and it returns the id of the newly created answer in the form of:
{'sucess': 'Upvoted the question'}