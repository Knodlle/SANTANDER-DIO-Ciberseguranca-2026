# SANTANDER-DIO-Ciberseguranca-2026

**Descrição do que foi feito na prática no curso**

---

## 1. Configurando o ambiente com Kali Linux e Metasploitable 2

Após baixar as duas ISOs e adicioná-las ao VirtualBox, tive que configurá-las para funcionar na rede interna (Host-Only).

**Criando a rede virtual `vboxnet0`:**

<img width="904" height="186" alt="image" src="https://github.com/user-attachments/assets/fc689ce3-201f-4e01-a15e-ce0121e1f738" />

<img width="881" height="298" alt="image" src="https://github.com/user-attachments/assets/32ae1030-ec99-4c76-a224-e57a824f25a4" />

<img width="881" height="298" alt="image" src="https://github.com/user-attachments/assets/55c86779-3024-4823-ba22-78d04fc19337" />

Configurando para as duas estarem na mesma rede.

---

## 2. Conferindo conexão entre as duas máquinas

Utilizei o comando `ip -a` no Metasploitable para verificar o IP da máquina e então, no Kali, utilizei o comando `ping 192.168.56.101` para verificar se estava tudo funcionando corretamente.

<img width="641" height="66" alt="image" src="https://github.com/user-attachments/assets/f15c3868-ae88-4b33-9f1f-b01ab567a0ff" />

**Resultado do ping.**

---

## 3. Força bruta no FTP

Primeiramente utilizamos `nmap` para fazer a enumeração, para verificar os serviços disponíveis.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

Após digitar no terminal do Kali Linux, observamos o serviço FTP aberto.

<img width="604" height="120" alt="image" src="https://github.com/user-attachments/assets/44c83e7d-b1e4-4ef7-b8e1-be587728b684" />

**Resultado do nmap.**

Após verificar as portas com nmap, iremos criar arquivos contendo nomes de usuários e senhas comuns com os seguintes comandos:

**Arquivo de usuários:**

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
```

**Arquivo de senhas:**

```bash
echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt
```

Com os arquivos criados, iremos utilizar a ferramenta Medusa para fazer o ataque brute force no serviço FTP.

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

<img width="618" height="282" alt="image" src="https://github.com/user-attachments/assets/704516a5-e500-4793-9941-fb9473ac8de6" />

**Resultado.**

E com isso podemos observar com sucesso que o usuário e a senha do serviço FTP no Metasploitable são:

- **User:** `msfadmin`
- **Password:** `msfadmin`

---

## 4. Força bruta em formulário Web (DVWA)

Nessa etapa iremos ter acesso a um site que é exposto de maneira proposital para fins de treino.

Com a nossa wordlist já criada, vamos utilizar a Medusa para fazer um ataque de força bruta na aplicação Web.

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http
-m PAGE: '/dvwa/login.php'
-m FORM: 'username=^User^&password=^PASS^&Login=Login'
-m 'FAIL=Login failed' -t 6
```

<img width="618" height="282" alt="image" src="https://github.com/user-attachments/assets/bacc1ca8-84ae-4c26-8037-47fdc66c5d90" />

**Resultado.**

Após a Medusa testar as diversas combinações de usuários e senhas da nossa wordlist, ela nos mostra as tentativas bem-sucedidas, mostrando as credenciais corretas para entrar no site.

---

## 5. Password Spraying e SMB

Nessa etapa, ao invés de tentarmos muitas senhas para os usuários, iremos testar diversos usuários, mas com poucas senhas, tornando o ataque mais sigiloso.

**Primeiro passo: enumeração utilizando Enum4Linux.**

```bash
enum4linux -a 192.168.56.101 | tee output.txt
```

Após esse comando podemos ter acesso aos usuários presentes no serviço SMB.

<img width="618" height="282" alt="image" src="https://github.com/user-attachments/assets/0925dafb-f333-4d71-b82b-2d01303498af" />

**Lista de alguns usuários expostos.**

Com essa informação criamos uma wordlist de usuários desse serviço e a utilizamos novamente com o Medusa + arquivo de senhas mais comuns para testar se algum usuário possui alguma senha fraca.

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

<img width="618" height="282" alt="image" src="https://github.com/user-attachments/assets/b4a6f6a7-a505-4f95-bc52-5c334a57ec71" />

**Resultado.**

Com isso conseguimos ter acesso ao usuário e senha, permitindo nosso acesso ao SMB utilizando o método de Password Spraying.
