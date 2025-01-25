# README: Deploying a Static Next.js App with Visitor Counter

## Project Overview

![Screenshot 2025-01-25 173229](https://github.com/user-attachments/assets/55efee14-ff2c-415c-8aa2-feb5dc9f8c75)

This project involves deploying a static Next.js TypeScript application to AWS S3 and using CloudFront as a CDN to serve the application. Additionally, it includes functionality to track the number of visitors to the site. Visitor count data is stored in DynamoDB and updated via an AWS Lambda function triggered by an API Gateway. An AWS CDK-based infrastructure configuration ensures seamless deployment of frontend updates to the S3 bucket.

---

## Features
1. **Static Next.js Application**: Hosted in an S3 bucket and served via CloudFront.
2. **Visitor Count Tracking**:
   - Tracks the number of visitors using DynamoDB.
   - A Lambda function updates the visitor count in DynamoDB.
   - API Gateway triggers the Lambda function.
3. **Automated Deployment**: Infrastructure as Code (IaC) with AWS CDK enables automated updates to the S3 bucket.

---

## Workflow
1. **Frontend Deployment**:
   - Create an S3 bucket and upload the `out` directory from the Next.js application.
   - Configure CloudFront as the CDN and attach appropriate permissions to ensure the `index.html` file is accessible via the CloudFront URL.
2. **Visitor Tracking Setup**:
   - A DynamoDB table with a global index is used to store the visitor count.
   - A Lambda function updates the count.
   - API Gateway serves as the interface for frontend to trigger the Lambda function.
3. **Infrastructure Management**:
   - CDK configuration ensures seamless updates to the S3 bucket when the frontend code changes.
   - Use the script `export-and-deploy` for automated deployment of changes.

---

## Prerequisites
1. Node.js and npm installed.
2. AWS CLI installed and configured.
3. AWS CDK installed globally (`npm install -g aws-cdk`).

---

## Setting Up the Project

### 1. S3 Bucket Setup
- Create an S3 bucket (`rahul-aws-resume-s3`) to host the static website.
- Enable public access and set up appropriate permissions.

### 2. CloudFront Configuration
- Create a CloudFront distribution and link it to the S3 bucket.
- Ensure CloudFront policy allows access to the S3 `index.html`.

### 3. Visitor Tracking Infrastructure
1. **DynamoDB Table**:
   - Create a DynamoDB table with a `count` field as a global index.
2. **Lambda Function**:
   - Write a Lambda function to increment and fetch the visitor count.
   - Add IAM permissions for the Lambda function to access DynamoDB.
3. **API Gateway**:
   - Configure an API Gateway to trigger the Lambda function.

### 4. Frontend Integration
- Use `useEffect` in the Next.js application to call the API endpoint whenever the page refreshes.
- Display the visitor count in the frontend.

---

## CDK Infrastructure Code

### Code Explanation
This CDK code handles deploying updates to an **existing** S3 bucket without creating a new bucket. It references an existing bucket by its name and syncs the contents of the `out` directory with the bucket's root directory.

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3deploy from 'aws-cdk-lib/aws-s3-deployment';
import * as s3 from 'aws-cdk-lib/aws-s3';

export class InfraStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, {
      ...props,
      env: { account: '975050133293', region: 'us-east-2' },
    });

    const bucketName = 'rahul-aws-resume-s3';

    const bucket = s3.Bucket.fromBucketName(this, 'ExistingBucket', bucketName);

    new s3deploy.BucketDeployment(this, 'DeployWebsite', {
      sources: [s3deploy.Source.asset('../out')],
      destinationBucket: bucket,
      destinationKeyPrefix: '',
    });
  }
}
```

### Key Points
1. **Referencing an Existing Bucket**:
   - `s3.Bucket.fromBucketName` ensures that the existing S3 bucket (`rahul-aws-resume-s3`) is used instead of creating a new one.
   - This prevents conflicts or duplicate buckets.

2. **Deploying Static Files**:
   - The `s3deploy.BucketDeployment` construct syncs files from the `out` directory to the bucket.
   - Only modified files are updated, ensuring efficient deployment.

3. **Region-Specific Deployment**:
   - The stack is explicitly configured for the `us-east-2` region.

---

## Deployment Script
To simplify the deployment process, the following script is added to the `package.json`:

```json
"scripts": {
  "export-and-deploy": "next build && cd infra && cdk deploy"
}
```

### Workflow
1. Build the Next.js application: `next build`.
2. Deploy the updated `out` directory to S3 using CDK: `cd infra && cdk deploy`.

---

## IAM Permissions
Ensure the following IAM permissions are configured:

1. **Lambda Permissions**:
   - Allow the Lambda function to read and update the DynamoDB table.
   - Example policy:
     ```json
     {
       "Effect": "Allow",
       "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
       "Resource": "arn:aws:dynamodb:us-east-2:975050133293:table/YourDynamoDBTableName"
     }
     ```
   - You can give lambda functions permission to access DynamoDB through IAM roles as well


2. **API Gateway Permissions**:
   - Allow API Gateway to trigger the Lambda function.
   - Example policy:
     ```json
     {
       "Effect": "Allow",
       "Action": "lambda:InvokeFunction",
       "Resource": "arn:aws:lambda:us-east-2:975050133293:function:YourLambdaFunctionName"
     }
     ```

---

## Adding API Gateway Permission to Lambda
Run the following AWS CLI command to allow API Gateway to invoke the Lambda function:

```bash
~ $ aws lambda add-permission \
  --statement-id c32b6f6b-3002-5d51-8ba8-0f16a0b2bb54 \
  --action lambda:InvokeFunction \
  --function-name "arn:aws:lambda:us-east-1:975050133293:function:VisitorCounterFunction" \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:975050133293:w1i6pme229/*/*/counter"
{
    "Statement": "{\"Sid\":\"c32b6f6b-3002-5d51-8ba8-0f16a0b2bb54\",\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"apigateway.amazonaws.com\"},\"Action\":\"lambda:InvokeFunction\",\"Resource\":\"arn:aws:lambda:us-east-1:975050133293:function:VisitorCounterFunction\",\"Condition\":{\"ArnLike\":{\"AWS:SourceArn\":\"arn:aws:execute-api:us-east-1:975050133293:w1i6pme229/*/*/counter\"}}}"
}
```

---

## Testing
1. Access the site via the CloudFront URL.
2. Refresh the page and confirm the visitor count increments.
3. Check the DynamoDB table for updated counts.

---

## Conclusion
This setup ensures:
- A highly performant and scalable static website deployment.
- Accurate visitor tracking with minimal backend resources.
- Seamless integration of frontend and backend updates.


