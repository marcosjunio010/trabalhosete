# Trabalho07 - Spring Boot + JWT + Keycloak

Este trabalho foi feito de forma simples e direta. Segue o que tem neste repositório e como rodar.

## O que foi feito
- Configurado projeto Spring Boot (Maven).
- Configurado Resource Server para validar JWT emitido pelo Keycloak.
- Endpoints:
  - `/public` -> aberto
  - `/user` -> requer role `user` ou `admin`
  - `/admin` -> requer role `admin`

## Como rodar (passo a passo mínimo)
1. Certifique-se que o Keycloak está rodando localmente no endereço: `http://localhost:8080` e que existe o realm `demo` e um client `spring-api`.
2. No terminal, rode:
   ```bash
   mvn clean package
   mvn spring-boot:run
   ```
   A aplicação vai rodar em `http://localhost:8081`.
3. Obtenha um token JWT no Keycloak (exemplo usando password grant, apenas para testes):
   ```bash
   curl -X POST "http://localhost:8080/realms/demo/protocol/openid-connect/token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "grant_type=password&client_id=spring-api&username=marcos&password=123"
   ```
4. Use o `access_token` retornado nas requisições:
   ```bash
   curl -H "Authorization: Bearer <ACCESS_TOKEN>" http://localhost:8081/user
   curl -H "Authorization: Bearer <ACCESS_TOKEN>" http://localhost:8081/admin
   ```

## Observações do aluno
- Fiz do jeito mais simples pra entregar o trabalho.  
- Se o professor quiser, posso melhorar ou ajustar o código.
