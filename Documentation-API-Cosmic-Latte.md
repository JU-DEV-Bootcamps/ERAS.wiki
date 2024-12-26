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
* GET https://staging.cosmic-latte.com/api/1.0/evaluations
* Requieres header with API key
* Response:

![image](https://github.com/user-attachments/assets/69eb4c5b-aa8c-43c4-8f8f-2bcb1bd6a1ed)



* GET https://staging.cosmic-latte.com/api/1.0/evaluations?$filter=parent eq 'evaluationSets:<ID Questionnaire>'
* GET https://staging.cosmic-latte.com/api/1.0/evaluations?$filter=name eq '<NOMBRE DE CUESTIONARIO>' => NO PUEDE LLEVAR SLASH EL NOMBRE "/"
* GET https://staging.cosmic-latte.com/api/1.0/evaluations?$filter=contains(name, 'Encuesta de caracterización - Académico') => NO PUEDE LLEVAR SLASH EL NOMBRE "/"





### POST




## Questionnaire
## 