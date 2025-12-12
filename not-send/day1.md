You are a cloud architect.

Generate a production-ready Azure → AWS integration architecture.

Requirements:
- Azure Function calls AWS Lambda
- Azure AD issues JWT token
- AWS validates token securely
- Use best practices
- Avoid deprecated services

Output:
1) Architecture JSON following this schema: 
-----
{
    "metadata": {
        "id": "template-01",
        "title": "Azure Function to AWS Lambda",
        "version": "1.0",
        "clouds": [
            "azure",
            "aws"
        ],
        "category": "cross-cloud-integration"
    },
    "components": [
        {
            "id": "azure_function",
            "type": "AzureFunction",
            "description": "Receives request and sends data to AWS"
        },
        {
            "id": "azure_ad",
            "type": "AzureADApp",
            "description": "Issues access tokens"
        },
        {
            "id": "api_gateway",
            "type": "AWSApiGateway",
            "description": "Receives authenticated requests"
        },
        {
            "id": "lambda",
            "type": "AWSLambda",
            "description": "Processes request"
        }
    ],
    "flows": [
        {
            "from": "azure_function",
            "to": "azure_ad",
            "action": "Request token"
        },
        {
            "from": "azure_function",
            "to": "api_gateway",
            "action": "Call API with token"
        },
        {
            "from": "api_gateway",
            "to": "lambda",
            "action": "Invoke Lambda"
        }
    ],
    "extensions": {}
}
------
2) Mermaid architecture diagram
3) Mermaid sequence diagram
4) Security notes
5) Assumptions
