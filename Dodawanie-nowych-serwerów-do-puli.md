# Instalacja publicznego klucza SSH do zarządzania przez Ansible

Przeklej poniższe polecenie do terminala uruchomionego z użytkownika, który ma prawo wykonywać polecenia jako root:

```
sudo mkdir /root/.ssh && sudo wget -O /root/.ssh/authorized_keys \
https://raw.githubusercontent.com/lokalni/kl-ansible/master/provisioning_key.pub
```

Następnie podeślij nam informacje o tym serwerze.

# Informacje, które musimy od Ciebie otrzymać:

Prosimy o trzymanie się poniższego formatu, bo to nam ułatwi życie:

`sponsor=twoja_nazwa sponsor_url=http://twoja_strona.pl region=województwo ansible_ssh_host=ad.re.s.ip`

Przykład:

`sponsor=fenio sponsor_url=http://fenski.pl region=slaskie ansible_ssh_host=1.2.3.4`
`sponsor=fenio sponsor_url=http://fenski.pl region=slaskie ansible_ssh_host=1.2.3.6 # drugi serwer`

Ściągawka z listą województw:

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