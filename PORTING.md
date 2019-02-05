In user dashboard, on clicking Porting Request, a porting form will be displayed. User will fill the form and submit it. Upon submission it will go to the new insurer and the new insurer will send the response within 15 days.
# HTTP Request:
{
"_id" :integer, "userName" :string, "age" :integer, "existingInsuranceCompany" :string, "existingPolicyId" : integer, "existingPolicyName" :string, "newInsuranceCompany" :string, "newPolicyName" :string, "diseases" :string[], "remainingWaitingPeriodForDiseases" :integer }


# HTTP Response:
{"formStatus" :string}


# Persistence Data Model:
{"requestId" :integer, "requestStatus" :string, "newInsuranceCompany" :string, "newPolicyName" :string}


# Producing Message Bus:
{"_id" :integer, "userName" :string, "age" :integer, "existingInsuranceCompany" :string, "existingPolicyId" : integer, "existingPolicyName" :string, "requestId" :integer, "requestStatus" :string, "newInsuranceCompany" :string, "newPolicyName" :string, "diseases" :string[], "remainingWaitingPeriodForDiseases" :integer }


# Consuming Message Bus:
{"_id" :integer, "userName" :string, "age" :integer, "existingInsuranceCompany" :string, "existingPolicyId" : integer, "existingPolicyName" :string, "newInsuranceCompany" :string, "newPolicyName" :string, "diseases" :string[], "remainingWaitingPeriodForDiseases" :integer, "formStatus" :string}


