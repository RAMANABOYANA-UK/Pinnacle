# System Design - AWS Architecture Explainer & Optimizer (AAXO)

## High-Level Architecture

User → Frontend → API Gateway → Lambda → Bedrock
                              ↓
                           S3 Storage
                              ↓
                        DynamoDB (Reports)

## Components

### 1. Frontend
- Built using React
- Allows file upload
- Displays AI-generated explanation
- Shows architecture summary

### 2. API Gateway
- Receives requests securely
- Routes to Lambda

### 3. AWS Lambda
- Processes input files
- Extracts services from diagrams
- Formats prompt for Bedrock

### 4. Amazon Bedrock
- LLM processes architecture data
- Generates explanations
- Detects risks
- Suggests improvements

### 5. Amazon Rekognition (Optional)
- Detect AWS service icons in images

### 6. Amazon S3
- Stores uploaded diagrams
- Stores generated reports

### 7. DynamoDB
- Stores analysis history
- User sessions

## Security
- IAM-based access
- No write access to user AWS accounts
- Encrypted storage (S3)

## Scalability
- Serverless architecture
- Auto-scaling Lambda
- Pay-per-use pricing

## Future Enhancements
- Real-time AWS account scanning
- Architecture simulation mode
- CI/CD integration
- Multi-language support