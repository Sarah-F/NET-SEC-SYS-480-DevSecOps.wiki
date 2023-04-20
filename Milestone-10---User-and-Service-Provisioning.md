# Milestone 10 - User and Service Provisioning

## 10.1 Users and Groups
### Build a CSV file of at least 100 users.  There should also be at least two groups. I used Chat GPT to generate a list of Marvel heroes and villains. I asked Chat GPT to append each user with either hero or villain, and created a csv file from the generated values
<img width="803" alt="Screen Shot 2023-04-20 at 4 44 36 PM" src="https://user-images.githubusercontent.com/60114072/233483602-b6e53aa2-ae95-402b-b0fc-87b868b28781.png">

### Build an Ansible Playbook that does the following:
* Creates a group for each unique group in the CSV file and places that group in the groups OU created in milestone 9.
* Creates a domain User and assigns that User to the appropriate group with a Random and Secure Password. 
  * There are a few ways to handle this.  One could preprocess the CSV file, creating a separate groups file and accounts file, augmenting it with a strong password field or do this on the fly.  You will need to somehow capture the password so that you can login during your test.  You may pretend that the user's password is emailed to them (this is precisely what is done on cyber.local each semester).  Be sure to drop the users in the custom accounts OU and the groups in the accounts/groups OU.  Safeguard any credential material by saving it outside your repository path and/or by vaulting it.
