# Lambda EC2 Connect Test

This project demonstrates how to create an EC2 instance
using AWS Lambda and verify the connection using
EC2 Instance Connect.

## What This Project Does

       1. Lambda function creates a new EC2 instance
       2. User connects to the instance using EC2 Instance Connect
       3. Basic Linux commands are verified inside the instance

## Architecture

Lambda -> EC2 Instance -> EC2 Instance Connect -> Terminal

### AWS Services Used

       - AWS Lambda (Python 3.12)
       - Amazon EC2 (Amazon Linux 2 AMI)
       - IAM Role for Lambda (EC2 Full Access)
- Security Group (Port 22 - SSH)

### Lambda Code

```python
import boto3

  def lambda_handler(event, context):
    ec2 = boto3.client('ec2')
    
    response = ec2.run_instances
     *   ImageId='ami-0c02fb55956c7d316',
     *   InstanceType='t2.micro',
     *   MinCount=1,
     *   MaxCount=1,
     *   TagSpecifications=
        'ResourceType': 'instance', 'Tags': 'Key': 'Name', 'Value': 'Lambda-Created-EC2'
    
    instance_id = response['Instances'][0]['InstanceId']
    
    return {
        'statusCode': 200,
        'body': f'EC2 Instance Created: {instance_id}

     _-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-

#### Steps Followed ####

    1. Create Lambda Function
      - Created Lambda function with Python runtime
      - Attached IAM Role with EC2 permissions

    2. Run Lambda Function
      - Tested the Lambda function
      - New EC2 instance was created successfully

    3. Fix Security Group
      - Opened the EC2 Security Group
      - Added Inbound Rule: SSH, Port 22, Source 0.0.0.0/0
      - This allowed EC2 Instance Connect to work

    4. Connect to EC2
      - Went to EC2 > Instances
      - Selected instance > Connect > EC2 Instance Connect
      - Successfully connected to terminal

  #### Commands Verified
       Commands executed inside EC2: 
       - whoami
       - pwd
       - ls
       - uptime
       
  #### Output
      - whoami -> ec2-user
      - pwd -> /home/ec2-user
      - ls -> empty (new instance)
      - uptime -> instance uptime displayed 

  ####Conclusion 
      Successfully created an EC2 instance using Lambda and verified the connection and basic Linux commands.

----UDAY