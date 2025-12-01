<h1 align="center">Criação de tabela normal e criação de tabela usando domínio (DOMAIN) no 
PostgreSQL</h1>


## ✅ 1. Criação de tabela normal
Exemplo
```
    CREATE TABLE clientes (
        id SERIAL PRIMARY KEY,
        nome VARCHAR(100) NOT NULL,
        email VARCHAR(150) UNIQUE NOT NULL,
        idade INT CHECK (idade >= 0),
        estado CHAR(2)
    );
```

### Como funciona
* A estrutura da tabela é definida campo por campo, com seus tipos, restrições e validações.

### Vantagens

* Simplicidade: fácil de entender e criar.
* Flexibilidade: cada tabela pode definir seus próprios tipos e validações.
* Indicado para casos simples ou para quem ainda está modelando o banco de dados.

### Desvantagens
* Repetição de regras (ex: validações de email, estados, padrões).
* Dificulta padronização entre várias tabelas do sistema.

## ✅ 2. Criação de domínio (DOMAIN) e uso em tabela

Um DOMAIN é como criar um tipo personalizado no PostgreSQL, com regras, constraints e padrões que podem ser reutilizados.

### 2.1 Criando um domínio

* Exemplo: domínio para estado brasileiro (UF):
```
    CREATE DOMAIN uf AS CHAR(2)
    CHECK (VALUE IN (
        'AC','AL','AP','AM','BA','CE','DF','ES','GO','MA','MT','MS','MG',
        'PA','PB','PR','PE','PI','RJ','RN','RS','RO','RR','SC','SP','SE','TO'
    ));
```

* Exemplo: domínio para email válido:
```
    CREATE DOMAIN email_type AS VARCHAR(150)
    CHECK (VALUE ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');
```
### 2.2 Criando tabela usando os domínios
```
    CREATE TABLE clientes (
        id SERIAL PRIMARY KEY,
        nome VARCHAR(100) NOT NULL,
        email email_type UNIQUE NOT NULL,
        estado uf NOT NULL
    );
```
## ⭐ Vantagens de usar DOMAIN

<details>
  <summary>1. Reuso </summary>

  > Se precisar do mesmo campo (UF, email, CPF, telefone) em várias tabelas, você reutiliza o domínio.

</details>

<details>
  <summary>2. Padronização </summary>

  > Todas as tabelas terão exatamente a mesma regra, reduzindo riscos de inconsistência.

</details>

<details>
  <summary>3. Menos repetição de código </summary>

  > Não precisa escrever validações em cada tabela.

</details>

<details>
  <summary>4. Manutenção facilitada </summary>

  > Alterar a regex de email → muda apenas no domínio, refletindo em todo o sistema.

</details>

<details>
  <summary>5. Segurança e integridade </summary>

  > Como o domínio concentra regras, fica mais difícil inserir valores fora do padrão.

</details>


## ❗ Desvantagens do domínio

* Pode ser mais complexo para iniciantes.
* Em casos muito específicos, pode engessar excessivamente um tipo de dado.


## 🎯 Resumo Final

| Tipo                  | Quando usar                                   | Pontos fortes                                          |
| --------------------- | --------------------------------------------- | ------------------------------------------------------ |
| **Tabela normal**     | Projetos pequenos, protótipos, regras simples | Simples, flexível                                      |
| **Tabela com DOMAIN** | Projetos grandes, necessidade de padronização | Reuso, padronização, menos erro, manutenção mais fácil |
