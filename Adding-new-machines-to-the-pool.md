# SSH public key installation for Ansible management

Copy & paste the following command (this is **one** line):

```
sudo mkdir /root/.ssh && sudo wget -O /root/.ssh/authorized_keys \
https://raw.githubusercontent.com/lokalni/kl-ansible/master/provisioning_key.pub
```

# Information you have to send us after deployment

Please make sure to send it in the following format (it will make our lives easier):

`sponsor=your_name sponsor_url=http://your_page.pl region=voivodeship ansible_ssh_host=ip.add.re.ss`

Example:

`sponsor=fenio sponsor_url=http://fenski.pl region=slaskie ansible_ssh_host=1.2.3.4`
`sponsor=fenio sponsor_url=http://fenski.pl region=slaskie ansible_ssh_host=1.2.3.6 # 2nd server`

List of voivodeships:

dolnoslaskie
kujawsko_pomorskie
lubelskie
lubuskie
lodzkie
malopolskie
mazowieckie
opolskie
podkarpackie
podlaskie
pomorskie
slaskie
swietokrzyskie
warminsko_mazurskie
wielkopolskie
zachodniopomorskie