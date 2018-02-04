# REST API Documentation

You will find all information about the rest api calls in this section.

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
{ id: Integer, question: String, date_created: String }

***

## Getting a list of questions
Returns a json object of a list of questions. By default this list is sorted in descending order by date created and it limits to 10 questions at most.

### URL:
/api/question/order=:order/limit=:limit/

### Method:
GET

### URL Parameters:
#### Optional parameters:
order = {asc, desc}
limit = Integer

### Success Response:
{ question_list: [{ id: int,
                    question: string,
                    date_created: string
                          }, ...]
}

***

## Saving a question in the database

### URL:
/api/question/

### Method:
POST

### Data Parameters:
#### Required Parameters
question = String
### Success Response:
It saves the question in the database and it returns the id of the newly created question in the form of:
{ id: int }


endpoint: /api/question/<id>/
GET:
returns the question that has the given id
Example: /api/question/1/ returns the question with the id of 1

endpoint: /api/question/order=<asc,desc>/limit=<int>/
GET:
returns at most <limit> amount of questions in an ascending or descending order. It currently orders by date created but that can be changed
