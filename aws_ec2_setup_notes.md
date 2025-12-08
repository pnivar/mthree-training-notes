# AWS EC2 Setup – mthree Linux Training

- Launched Amazon Linux 2023 EC2 instance (t3.micro) in AWS.
- Connected from Windows 11 using Git Bash and SSH with a .pem key.
- Fixed key permissions with: `chmod 400 mthree-ec2-key.pem`.
- Verified connection as user `ec2-user`.
- Confirmed Git is installed on the instance.
- Configured Git username and email to match my GitHub account.
- Cloned my training repo: `mthree-training-notes`.
- Created test file `ec2_test.txt` from the EC2 instance.
- Committed and pushed changes back to GitHub successfully.

This EC2 instance is now ready to be used for the Linux command practice required in the mthree training.
