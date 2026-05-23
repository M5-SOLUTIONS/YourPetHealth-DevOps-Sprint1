# YourPetHealth

## Descrição do projeto

O YourPetHealth é uma API REST desenvolvida em Java com Spring Boot para gerenciamento veterinário, permitindo o cadastro de responsáveis, pets, veterinários, consultas e histórico clínico. O sistema utiliza Oracle Database para persistência de dados, arquitetura em camadas, DTOs, validações com Bean Validation e documentação interativa com Swagger.

A plataforma foi criada para facilitar a rotina de clínicas veterinárias e responsáveis de pets, centralizando informações importantes em um único sistema. Entre os principais benefícios estão:

- organização do histórico clínico dos animais
- agilidade no agendamento e gerenciamento de consultas
- melhor controle das informações veterinárias
- redução de erros manuais e perda de dados
- facilidade de acesso às informações dos pets
- melhoria no atendimento ao cliente
- otimização da rotina administrativa da clínica veterinária

---

### Arquitetura:

![Arquitetura](imagens/Imagem_Arquitetura.png)

---

# How to

## 1. Criar a VM na Azure

O script `cria-vm.sh` cria e configura toda a infraestrutura na Azure automaticamente.
Ele provisiona a VM, abre as portas necessárias e instala Git, Docker e Azure CLI dentro da VM.

Execute no Azure CLI:

```bash
chmod +x cria-vm.sh
```
```bash
sed -i 's/\r$//' cria-vm.sh
```

```bash
./cria-vm.sh
```

Ao final, o script exibe o IP público e o comando SSH:

```
=============================
VM CONFIGURADA COM SUCESSO!
=============================

Para conectar via SSH execute:
ssh admlnx@<IP_PUBLICO>

Senha: {SENHA QUE ESTA NO cria-vm.sh}
```

---

## 2. Acessar a VM via SSH

```bash
ssh admlnx@<IP_PUBLICO>
```

---

## 3. Clonar o repositório

Dentro da VM, clone o projeto:

```bash
git clone https://github.com/M5-SOLUTIONS/YourPetHealth-DevOps-Sprint1
```

```bash
cd YourPetHealth-DevOps-Sprint1
```

---

## 4. Configurar o arquivo `.env`

O arquivo `.env` **não está no repositório** por segurança. Crie-o manualmente dentro da VM,
na mesma pasta do `docker-compose.yml`:

```bash
touch .env
```

```bash
nano .env
```

Cole e preencha com os seus valores:

```env
ORACLE_PASSWORD=sua-senha-sys
ORACLE_DATABASE=db_oracle
APP_USER=USER_ORACLE
APP_USER_PASSWORD=sua-senha-app
SPRING_DATASOURCE_URL=jdbc:oracle:thin:@//oracle-db:1521/db_oracle
SPRING_DATASOURCE_USERNAME=USER_ORACLE
SPRING_DATASOURCE_PASSWORD=sua-senha-app
```

Salve com `Ctrl+O` e saia com `Ctrl+X`.

---

## 5. Subir os containers

```bash
docker compose up -d --build
```

Na **primeira execução**, o Oracle leva aproximadamente 3 minutos para inicializar.
Acompanhe o progresso com:

```bash
docker logs -f oracle-db
```

Quando aparecer a mensagem abaixo, o banco está pronto e a API sobe automaticamente:

```
DATABASE IS READY TO USE!
```

---

## 6. Testar os containers

### 6.1 Testar o banco Oracle

Entre no container e abra o SQL*Plus:

```bash
docker exec -it oracle-db sqlplus USER_ORACLE/sua-senha-app@//localhost:1521/db_oracle
```

Liste as tabelas criadas pelo Spring:

```sql
SELECT table_name FROM user_tables ORDER BY table_name;
```

Saia com:

```sql
EXIT;
```

### 6.2 Testar a API Spring Boot

Verifique se a API está respondendo (copie e cole no seu navegador):

```bash
http://{IP_PUBLICO}:8080/swagger-ui/index.html
```

```
http://<IP_PUBLICO>:8080
```

---

## 7. Comandos úteis

| Ação | Comando |
|---|---|
| Ver logs da API | `docker logs -f api` |
| Ver logs do banco | `docker logs -f oracle-db` |
| Parar tudo | `docker compose down` |
| Parar e apagar os dados | `docker compose down -v` |
| Reiniciar só a API | `docker compose restart api` |
| Ver containers rodando | `docker ps` |