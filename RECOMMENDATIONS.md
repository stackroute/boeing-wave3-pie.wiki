# **RECOMMENDATIONS**

The Recommendation Service uses neo4j database to recommend policies to the policy holder based on his profile.The Recommendation Service interacts with the Policy holder service to get the details of the policy holder to recommend services. The Recommendation service interacts with the Insurance Company to add new policies and companies registered to the neo4j database.

 ## HTTP Requests:
{ "user_id": integer,"policy_id":integer,"company_id":integer,"age":integer,"location":string
}

## HTTP Response:
{ "company_name":string,"policy_name":string,"entry age":integer,"
}