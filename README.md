# 6F - AWS | AI Support

One AWS account. Two web EC2 instances behind an ALB in Mumbai (`ap-south-1`). One Docker host in Hyderabad (`ap-south-2`). The dashboard checks AWS on demand when you submit a chat message.

## 1. Verify the Mumbai web tier

1. In **EC2 → Instances**, launch two Linux instances in the same VPC. Use Amazon Linux 2023 for the commands below. Attach an EC2 role with the `AmazonSSMManagedInstanceCore` policy. Make sure SSM Agent is running and the instances can reach Systems Manager endpoints over HTTPS.
2. On each instance, install Apache and use a different page label on each host. For Nginx, install the `nginx` package, enable `nginx`, and put the page in `/usr/share/nginx/html/index.html`. On Ubuntu, Apache uses the `apache2` package and service name.

   ```bash
   sudo dnf install -y httpd
   echo "Web host 1" | sudo tee /var/www/html/index.html
   sudo systemctl enable --now httpd
   curl -fsS http://localhost/
   ```

3. In **EC2 → Target Groups**, create an **Instances** target group on HTTP port 80 with health check path `/`. Register the two web instances.
4. In **EC2 → Load Balancers**, create an **Application Load Balancer** in the same VPC using subnets in two Availability Zones. For an internet-facing lab ALB, choose two public subnets. Configure an HTTP port 80 listener to forward to the target group. Allow port 80 on the ALB security group from your test network. Allow port 80 on the web instance security group from the ALB security group.
5. Confirm both targets show **healthy** and the ALB DNS name serves your test page. Record the two instance IDs and target group ARN. In **Systems Manager → Fleet Manager → Managed nodes**, confirm both web instances appear as managed nodes.

## 2. Create the Mumbai Systems Manager command

1. In **Systems Manager → Documents → Create document → Command or Session**, create a **Command document** named `6F-WebServiceControl`. Choose **JSON** and paste `web-service-command.json`. The app uses document version 1.
2. In **Systems Manager → Run Command**, run that document with `Action=status` and the installed `Service` value on one target. Expect `active`. Repeat on the second target with its own service value.

[SSM Command document parameters](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-syntax-data-elements-parameters.html)

## 3. Set up S3 deletion history

1. Open **CloudTrail → Trails**. Use a multi-Region trail for buckets across Regions. Keep **Write management events** enabled to capture `DeleteBucket`.
2. Add **S3 object data events** for the buckets you want to audit. Include write events or filter to `DeleteObject` and `DeleteObjects`. Preserve existing trail selectors when editing a trail.
3. In the trail's **CloudWatch Logs** settings, enable delivery to a log group and give CloudTrail the delivery role requested by the console. Record the log group name and its Region. Use retention of at least seven days for the dashboard's seven-day search.
4. After logging is active, delete a disposable test object and wait for the event to reach CloudWatch Logs. Use the app to search for that object. If logging was disabled at the time of a deletion, or the event is outside the configured search window, the result can be empty. The Caller column shows the identity recorded by AWS, including role sessions.

[S3 CloudTrail events](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html) · [Deliver CloudTrail events to CloudWatch Logs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/send-cloudtrail-events-to-cloudwatch-logs.html)

## 4. Create the Hyderabad agent role and launch EC2

1. In **IAM → Policies → Create policy → JSON**, paste `agent-policy.json` after replacing the placeholders. Use your account ID, the two Mumbai instance IDs, the audit log group and its Region, and the allowed S3 bucket ARN(s). Add one ARN per bucket you want to browse. The bucket list shows the account's bucket names.
2. In Mumbai, open **Amazon Bedrock → Cross-Region inference** and open the inference profile you will use. Replace `BEDROCK_INFERENCE_PROFILE_ARN` with that profile ARN and replace `BEDROCK_DESTINATION_MODEL_ARN` with **all** foundation-model ARNs in the profile, as separate JSON entries. With an AWS CLI administrator session, you can retrieve those values with:

   ```bash
   aws bedrock get-inference-profile --region ap-south-1 \
     --inference-profile-identifier apac.amazon.nova-lite-v1:0 \
     --query '{Profile:inferenceProfileArn,Models:models[].modelArn}'
   ```

   If you use another profile, update `BEDROCK_MODEL_ID` and `BEDROCK_REGION` in the app configuration as needed. Your account and organization policies must permit invocation in the profile's destination Regions.
3. In **IAM → Roles → Create role**, select **AWS service → EC2** and attach the policy you created. Attach this role to the **Hyderabad** EC2 as its instance profile. An existing EC2 can be updated under **Actions → Security → Modify IAM role**.
4. Launch an Amazon Linux 2023 instance in **Hyderabad**. Set **IMDSv2 required** and **metadata response hop limit 2** so Docker can use the instance profile. Give the instance outbound network access to GitHub, package and image registries, and the required AWS APIs. For the SSH tunnel below, allow inbound SSH from your IP and assign a public IP to the instance.

[Bedrock inference profile details](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-view.html) · [EC2 metadata options for containers](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-IMDS-new-instances.html)

## 5. Clone and run the dashboard in Hyderabad

Create a GitHub repository named `ai-agent-support-aws-services` and upload the contents of this folder, including the hidden template and ignore files. For a private repo, configure GitHub clone access on the Hyderabad host first.

```bash
sudo dnf install -y docker git
sudo systemctl enable --now docker
git clone https://github.com/YOUR_ORG/ai-agent-support-aws-services.git
cd ai-agent-support-aws-services
umask 077
cp .env.example .env
nano .env
```

Enter the two Mumbai instance IDs, each service name, the target group ARN, your audit log settings and your Bedrock settings. Keep `APP_USERNAME=6fadmin`. Enter the requested lab password in `APP_PASSWORD` on the instance. Keep `.env` out of Git.

```bash
sudo docker build -t ai-agent-support-aws-services .
sudo docker run -d --name aws-support --restart unless-stopped \
  --env-file .env -p 127.0.0.1:8501:8501 ai-agent-support-aws-services
sudo docker logs --tail 30 aws-support
```

Open the dashboard from your laptop through the Hyderabad EC2 public IP using an SSH tunnel:

```bash
ssh -i /path/to/key.pem -N -L 8501:127.0.0.1:8501 ec2-user@HYDERABAD_PUBLIC_IP
```

Keep the tunnel open and visit [http://localhost:8501](http://localhost:8501). For a direct browser URL on the public IP, publish through an HTTPS reverse proxy and use a fresh password before enabling public access.

## 6. Validate from the chat

| Prompt | Expected result |
|---|---|
| Check Mumbai web service status | Both EC2 states, web service states, and ALB health. If one running host has a stopped web service, the app offers a start approval. |
| Stop Apache on web2 | Shows the exact host and configured service. Approve using the button or type `Approved`. Stop one host for the test and keep the other healthy. |
| Start Apache on web2 | Shows a new approval. After execution the app reports the web service state. Recheck ALB health after its health-check interval. |
| List S3 buckets | Account bucket names. |
| List objects in my-bucket with prefix reports/ | Up to 100 matching object names and sizes. |
| Who deleted reports/test.txt from my-bucket? | Matching successful CloudTrail records from the last seven days and the recorded caller. |
| List IAM users | IAM users with group names, direct policy names, and group policy names. For federated AWS SSO account access, use IAM Identity Center account assignments and permission sets. |

If the SSM command times out, check its command ID under **Run Command → Command history** before retrying. If Bedrock returns AccessDenied, check the source inference profile ARN, destination model ARNs, and any organization Region restrictions. For container credential errors, verify the EC2 role association and IMDSv2 hop limit.
