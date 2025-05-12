# 🧩 Diagramas de Negócio – Tempo Bem Gasto

Esta seção descreve os **casos de uso principais** do sistema, assim como **estórias de usuário** representando cenários reais de interação com a plataforma.

---

## 🎯 Casos de Uso

![Casos de Uso](./assets/casos_de_uso.png)

- **Cadastrar ONG**
- **Cadastrar voluntário**
- **Buscar oportunidades**
- **Se candidatar a uma vaga**
- **Gerenciar perfil**
- **Responder mensagens**

---

## 📖 Estórias de Usuário

> Formato: _Eu como [persona/usuário], desejo [funcionalidade], para que [benefício]._

## 🧍 Estória 1 - Voluntário
### ➡ CENÁRIO: **Cadastro no aplicativo (como voluntário)**  
### **RESUMO DE NECESSIDADE DO NEGÓCIO**  
**Eu como** voluntário interessado em participar de ações sociais.
**Desejo que** o aplicativo me permita criar uma conta de forma rápida e intuitiva.
**Para que** eu tenha acesso às oportunidades de voluntariado disponíveis.
**Para que** eu possa gerenciar minha participação em atividades sociais sem dificuldades.

### **JUSTIFICATIVA**  
O cadastro é essencial para que o voluntário possa visualizar, se inscrever e participar das ações. Deve ser simples e acessível, pois usuários podem desistir caso o processo seja burocrático.  

### **RESUMO DA ENTREGA**
- Tela de cadastro intuitiva e responsiva.
- Validação de e-mail para evitar cadastros falsos.
- Aceite dos Termos de Uso e Política de Privacidade antes da conclusão do cadastro.  

### **CRITÉRIOS DE ACEITE / NECESSIDADE DE DESENVOLVIMENTO**  
  
**Cenário 1 - Cadastro bem-sucedido**  
**Dado que** o usuário acessa a tela de cadastro.  
**Quando** ele preenche todos os campos corretamente e aceita os Termos de Uso.  
**Então** o sistema cria a conta e redireciona para a tela inicial.  

**Cenário 2 - Falha por dados inválidos**  
**Dado que** o usuário tenta se cadastrar.  
**Quando** ele insere um e-mail inválido ou senha fraca.  
**Então** o sistema exibe uma mensagem de erro e solicita a correção dos dados.  

**Cenário 3 - Falha na validação do e-mail**  
**Dado que** o usuário se cadastrou no app.  
**Quando** ele tenta acessar sem confirmar o e-mail.  
**Então** o sistema bloqueia o login e exibe uma mensagem solicitando a verificação.  

**Cenário 4 - Termos de Uso não aceitos**  
**Dado que** o usuário tenta concluir o cadastro.  
**Quando** ele não marca a opção de aceitar os Termos de Uso.  
**Então** o sistema impede o cadastro e exibe um alerta solicitando o aceite.  

---

## 🧍 Estória 2 - Voluntário
### ➡ CENÁRIO: **Cadastro no projeto**  
### **RESUMO DE NECESSIDADE DO NEGÓCIO**  
**Eu como** voluntário interessado em uma oportunidade de trabalho social.
**Desejo que** o aplicativo me permita me inscrever de forma simples e rápida.
**Desejo que** eu possa visualizar todas as informações antes de confirmar a inscrição.
**Para que** eu tenha certeza de que a vaga corresponde ao que procuro.
**Para que** a ONG receba meu interesse e possa me aceitar no projeto.

### **JUSTIFICATIVA**  
O cadastro no projeto precisa ser direto e sem burocracias, garantindo que os voluntários se inscrevam com confiança.   

### **RESUMO DA ENTREGA**
- Tela clara com detalhes da vaga antes da inscrição.
- Botão direto para se inscrever.
- Confirmação automática da inscrição ou necessidade de aprovação pela ONG.    

### **CRITÉRIOS DE ACEITE / NECESSIDADE DE DESENVOLVIMENTO**  
  
**Cenário 1 - Inscrição bem-sucedida**  
**Dado que** o usuário encontrou um projeto de interesse.  
**Quando** ele clica no botão de inscrição e confirma sua participação.  
**Então** o sistema exibe uma mensagem de sucesso e adiciona o evento à sua agenda.  

**Cenário 2 - Aprovação pendente**
**Dado que** o projeto exige aprovação da ONG.  
**Quando** o usuário se inscreve.  
**Então**  o sistema exibe a mensagem "Inscrição pendente de aprovação pela ONG".  

**Cenário 3 - Inscrição rejeitada**
**Dado que** o usuário se inscreveu em um projeto.  
**Quando** a ONG recusa sua participação por falta de requisitos.  
**Então** o sistema exibe uma mensagem informando o motivo da rejeição e sugere outras oportunidades.  

---