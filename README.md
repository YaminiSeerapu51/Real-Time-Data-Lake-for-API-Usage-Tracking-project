# Real-Time-Data-Lake-for-API-Usage-Tracking-project
A serverless data lake solution built on AWS for tracking and analyzing API usage in real-time. This project leverages AWS CDK (Python) to automate infrastructure provisioning and management, enabling scalable processing of high-volume API usage data.

## Architecture Overview

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│                 │     │                  │     │                  │
│  API Gateway    │────▶│  EventBridge     │────▶│  Lambda          │
│  (API Sources)  │     │  (Event Bus)     │     │  (Processing)    │
│                 │     │                  │     │                  │
└─────────────────┘     └──────────────────┘     └────────┬─────────┘
                                                         │
                                                         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────┐     ┌──────────────────┐     ┌────────────────┐  │
│  │                  │     │                  │     │                │  │
│  │  S3 Data Lake    │◀────│  Kinesis         │◀────│  Lambda        │  │
│  │  (Processed Data)│     │  (Streaming)     │     │  (Aggregation) │  │
│  │                  │     │                  │     │                │  │
│  └──────────────────┘     └──────────────────┘     └────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Key Features

- **Serverless Architecture**: Fully managed AWS services eliminate server maintenance
- **Real-time Processing**: Handles high-volume API usage streams with low latency
- **Scalable Data Lake**: Built on Amazon S3 for unlimited storage and processing
- **Infrastructure as Code**: Deployable with AWS CDK and CloudFormation
- **Multi-environment Support**: Seamless deployments across Dev and Prod environments
- **Built-in Testing**: Includes load testing framework for validation

## Prerequisites

- AWS Account with appropriate permissions
- AWS CLI configured with credentials
- Node.js (v14 or later)
- Python 3.8 or later
- AWS CDK Toolkit (v2.0.0 or later)

## Getting Started

### 1. Clone the Repository
```bash
git clone <repository-url>
cd real-time-data-lake
```

### 2. Install Dependencies
```bash
# Install Python dependencies
pip install -r requirements.txt

# Install Node.js dependencies
npm install -g aws-cdk
```

### 3. Bootstrap AWS Environment
```bash
cdk bootstrap aws://ACCOUNT-NUMBER/REGION
```

### 4. Deploy the Stack
```bash
# Deploy to development environment
cdk deploy --context env=dev

# Deploy to production environment
cdk deploy --context env=prod
```

## Project Structure

```
real-time-data-lake/
├── app.py                     # CDK application entry point
├── cdk.json                   # CDK configuration
├── requirements.txt           # Python dependencies
├── README.md                  # This file
├── src/
│   ├── __init__.py
│   ├── infrastructure/        # CDK stack definitions
│   │   ├── __init__.py
│   │   ├── api_gateway_stack.py
│   │   ├── data_lake_stack.py
│   │   └── event_processing_stack.py
│   └── lambdas/               # Lambda function code
│       ├── data_processor/
│       │   └── app.py
│       └── data_aggregator/
│           └── app.py
└── tests/
    ├── unit/                  # Unit tests
    └── load_testing/          # Load testing scripts
```

## Load Testing

To validate the pipeline's performance, a load testing framework is included:

```bash
cd tests/load_testing
python load_test.py --events 500 --concurrency 10
```

## Monitoring and Alerts

The stack includes CloudWatch dashboards and alarms for monitoring:
- API Gateway metrics (4xx/5xx errors, latency)
- Lambda function metrics (duration, errors, throttles)
- S3 storage and request metrics
- Custom business metrics

## Security

- All data is encrypted at rest using AWS KMS
- IAM roles with least privilege access
- VPC endpoints for private communication between services
- CloudTrail logging enabled for all API activity

## Cost Optimization

- S3 Intelligent-Tiering for cost-effective storage
- Lambda auto-scaling based on load
- Provisioned concurrency for consistent performance
- Cost allocation tags for resource tracking

## To Contribute others

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Acknowledgments

- AWS CDK Team
- Serverless Framework Community
- Open Source Contributors
