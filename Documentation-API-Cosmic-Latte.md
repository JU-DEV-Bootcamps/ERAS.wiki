# Endpoints
## Nomenclature
* Questionnaire
* Evaluation
*  ... 
*  ... 
*  ... 

## Authorization: Add header "x-apikey" with Api key


## Evaluations 
### Get all evaluations: 
This endpoint returns all the evaluations related to the API key. (Even if there are several surveys, it returns all the evaluations together) 
* Requieres header with API key
* GET https://staging.cosmic-latte.com/api/1.0/evaluations
* GET https://staging.cosmic-latte.com/api/1.0/evaluations?$filter=parent eq 'evaluationSets:**ID_Questionnaire**'
* GET https://staging.cosmic-latte.com/api/1.0/evaluations?$filter=name eq "**NOMBRE_DE_CUESTIONARIO**" => It cant have slash "/"
* GET https://staging.cosmic-latte.com/api/1.0/evaluations?$filter=contains(name, 'Encuesta de carac') => It cant have slash "/"
* Response: List with evaluations

![image](https://github.com/user-attachments/assets/69eb4c5b-aa8c-43c4-8f8f-2bcb1bd6a1ed)


### Get results of an evaluation by its ID (sent in the body)
POST: https://staging.cosmic-latte.com/api/1.0/evaluations/exec/evaluationAnswers 
* Requires header with API key
* Requires body with: **{ "@data": {  "_id": "ID_EVALUACION" } }**
* Response: Details of an evaluation

![image](https://github.com/user-attachments/assets/0903a483-a1f5-464a-a780-fad56bea1dc5)




## 