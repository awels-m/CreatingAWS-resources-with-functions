# CreatingAWS-resources-with-functions

Project scope and intent
In this mini-project, I automated the provisioning of two core AWS resource types using Bash functions driven by the AWS CLI. The first function focuses on programmatically launching EC2 instances. The second function automates the creation of multiple S3 buckets using an array of department names. Throughout, I relied on the official AWS CLI command reference to select the correct sub-commands and arguments, verified prerequisites such as an existing EC2 key pair, and added basic result checks using the special exit-status variable to print clear success or failure messages.

Part 1 – Planning the two functions
The work began with a clear division of responsibilities:

1. a function dedicated to provisioning EC2 instances; and
2. a second function dedicated to creating multiple S3 buckets.

This separation made the script readable and modular. Each function encapsulates a single task and can be maintained or extended independently.

Part 2 – Researching the EC2 run-instances command (official reference)
Before writing the EC2 function, I opened the AWS CLI Command Reference and navigated to the EC2 service section. From the list titled “Available Commands,” I searched for the exact sub-command that starts instances. Using the page search for the term “run-instances,” I jumped directly to its documentation. This page enumerates every argument accepted by the run-instances call and provides example invocations, expected outputs, and links to sub-topics explaining specific flags.

I reviewed the example that demonstrates the minimum arguments:
• image-id: the AMI to boot from.
• instance-type: the size of the instance (for this project, t2.micro).
• key-name: the existing EC2 key pair that will let me connect to the instance via SSH.
• count: the number of instances to launch in one call.
• region: the target AWS region for the run.

Part 3 – Confirming the key pair prerequisite
The documentation emphasises that the key pair must already exist. I acknowledged this prerequisite and, if a key pair was not present, I would create it from the EC2 Console before running the CLI command. The instruction flow explicitly reminds the user that “MyKeyPair” is a placeholder that must be replaced with the actual created key pair name in the account and region being used.

Part 4 – Translating the reference example to our parameters
Using the documentation’s pattern, I prepared an example command with the parameters that the project specified. The structure was:

aws ec2 run-instances with the following key arguments:
–image-id set to the chosen AMI ID,
–instance-type set to t2.micro,
–count set to 5 when demonstrating multiple launches,
–key-name set to the existing key pair,
–region set explicitly so the CLI does not default to an unintended region.

This confirmed the minimal working anatomy of the call we would place inside the function.

Part 5 – Implementing the EC2 function in the Bash script
I then created a Bash script header and defined a function named create_ec2_instances.

Inside the function I explicitly declared variables to hold the key parameters:
• instance_type kept the value t2.micro,
• ami_id stored the AMI identifier seen in the example,
• count represented how many instances to launch in one call,
• region identified the target AWS region.

Using these variables, I assembled the aws ec2 run-instances command. Immediately after the CLI returned, I evaluated the special Bash variable “$?” which stores the exit status of the most recently executed command. A zero value indicates success; any non-zero value indicates failure. I printed a clear message reflecting the result so the script’s output is self-explanatory when reviewed later.

Finally, outside the function body, I invoked create_ec2_instances so the function actually runs when the script is executed. This arrangement allows the function to be reused or commented out easily without modifying the body itself.

Key concept highlighted at this point:
• The “$?” exit code check: this is critical error-detection glue when automating AWS CLI calls, ensuring each step explicitly reports its status.

Part 6 – Preparing to automate S3 bucket creation
Before writing the S3 function, I revisited the AWS CLI reference for S3, specifically the s3api create-bucket command, because it offers consistent, explicit control over bucket creation and region targeting. The project goal here was to create five buckets—one per department: Marketing, Sales, HR, Operations, and Media—using a consistent naming convention.

To support this, I introduced an array in Bash, which is the most natural structure for storing a fixed set of labels I need to iterate over. Arrays in Bash allow indexed access and easy iteration with a for loop, letting the function scale to any number of departments by modifying a single definition line.

Part 7 – Implementing the S3 function with an array
I defined a function named create_s3_buckets. At the top of the function, I set a company prefix variable named company (with the value “datawise” as shown in the material) so that all bucket names start uniformly and remain traceable to the organisation. Next, I declared an array variable named departments containing the five department names: Marketing, Sales, HR, Operations, and Media.

I then started a for-loop that iterates over every element in the departments array. Within the loop, I constructed a bucket_name value from three parts:

1. the company prefix,
2. the current department name from the loop, and
3. the suffix “-Data-Bucket”.

This construction ensures each bucket name is predictable, readable, and unique per department, for example datawise-Marketing-Data-Bucket, datawise-Operations-Data-Bucket, and so on.

Part 8 – Creating each S3 bucket and checking the result
Still inside the loop, I called aws s3api create-bucket with the bucket_name and an explicit region argument. Immediately after the command executed, I again inspected the exit code with the “$?” variable to determine whether the bucket creation succeeded. If the exit status equaled zero, I printed “S3 bucket ‘bucket_name’ created successfully.” If not, I printed “Failed to create S3 bucket ‘bucket_name’.” This gave per-bucket feedback for all five iterations.

Once the loop finished iterating through the departments array, the function reached its closing brace and ended cleanly. After the function definition, I invoked create_s3_buckets so the buckets were actually created when running the script.

Part 9 – Explaining the array syntax and element access
To reinforce the new concept, I demonstrated how Bash addresses elements in an array. The departments array was defined as:
Marketing, Sales, HR, Operations, and Media.

Access by index uses zero-based positional references. For example, the fourth logical name, “Operations,” is accessed with the index [3]. I echoed “${departments[3]}” to confirm the value printed was “Operations.” This illustrated how the loop enumerates elements and how to retrieve any single department name directly, which is useful when debugging or selectively re-running an operation for one department.

Part 10 – Final review of the function structure at this point
At this stage, the script contains:
• A Bash shebang line.
• A function create_ec2_instances that prepares instance_type, ami_id, count, and region; runs aws ec2 run-instances; checks “$?”; and prints result messaging; followed by a direct call to create_ec2_instances.
• A function create_s3_buckets that:
– defines the company prefix,
– declares a departments array with five department names,
– loops through the array to compose a bucket_name for each department,
– calls aws s3api create-bucket with bucket_name and region,
– checks “$?” to print success or failure for each bucket;
– then ends the function and, after the closing brace, calls create_s3_buckets.

This matches the point in the material that states “The complete script till this stage will now look like this,” i.e., up to and including the EC2-creation function, the S3-creation function with arrays, the per-command exit-status checks, and the invocation lines for both functions.

Feedback request
I would appreciate feedback on clarity, structure, and technical accuracy. To fully understand the moving parts, I deliberately went beyond simply copying the example commands. I studied the official AWS CLI reference pages for both ec2 run-instances and s3api create-bucket to verify the role of each argument, confirm prerequisites like key pair presence, and recognise region-related requirements. I also experimented with Bash array indexing and echoing out intermediate variables to validate bucket name construction and loop behaviour. These additional explorations helped me internalize why the script is organized this way and prepared me to troubleshoot quickly if any argument or region setting were to cause errors in a different environment.

Conclusion
In summary, I implemented two focused Bash functions that automate AWS resource creation. The EC2 function launches instances using documented arguments for AMI, instance type, key name, count, and region, and it prints clear outcome messages based on the exit code. The S3 function introduces arrays to hold department names, iterates to form consistent bucket names with a company prefix and a data suffix, calls the s3api create-bucket command with an explicit region, and reports success or failure for each department. I stopped precisely at the point where the material indicates the script is complete for this stage, with both functions defined and invoked and with exit-status checks included. The images below depict this process and align step-by-step with the explanation above.

![1img](./1img.png)
![2img](./2img.png)
![3img](./3img.png)
![4img](./4img.png)
![5img](./5img.png)
![6img](./6img.png)
![7img](./7img.png)
![8img](./8img.png)
![9img](./9img.png)
![10img](./10img.png)
![11img](./11img.png)
![12img](./12img.png)
![13img](./13img.png)
![14img](./14img.png)
![15img](./15img.png)
