# Contribuindo para o Projeto

Obrigado por se interessar em contribuir! Este documento explica o processo recomendado para colaborar com o projeto de forma organizada e consistente.

---

## 🚀 Fluxo de Contribuição

### 1. Faça um Fork do Repositório

Crie sua própria cópia do projeto clicando no botão **Fork** no GitHub.

### 2. Clone o Fork

```bash
git clone https://github.com/seu-usuario/seu-fork.git
cd seu-fork
```

### 3. Crie uma Branch Descritiva

Crie uma branch específica para suas alterações:

```bash
git checkout -b feature/nome-da-sua-feature
```

Use nomes de branch claros e objetivos, como:

* `feature/novo-provider-animefire`
* `fix/erro-no-endpoint`
* `docs/ajuste-documentacao`

---

## 📚 Desenvolvimento de Providers

Se você pretende adicionar ou modificar um provider, consulte antes a documentação oficial:

👉 **Documentação de Providers**: [https://github.com/yzPeedro/SugoiAPI/wiki/Providers](https://github.com/yzPeedro/SugoiAPI/wiki/Providers)

Essa documentação detalha regras, estruturas e o comportamento esperado dos providers.

### 🛠 Criando um Provider Automático

O projeto inclui um comando que gera automaticamente um provider seguindo o padrão da aplicação:

```bash
php bin/console app:create-provider
```

Recomendamos fortemente utilizá-lo para manter a padronização do código.

---

## 🧪 Boas Práticas de Código

* Siga a estrutura já existente no projeto.
* Mantenha consistência de estilo.
* Evite adicionar dependências desnecessárias.
* Teste seu código antes de enviar.

Você também pode limpar o seu código utilizando o comando

```bash
php vendor/bin/php-cs-fixer fix -v
```

---

## 📤 Enviando Suas Alterações

Após finalizar sua contribuição:

1. Adicione e commit suas mudanças:

   ```bash
   git add .
   git commit -m "Descrição clara e objetiva da mudança"
   ```

2. Envie para seu fork:

   ```bash
   git push origin feature/nome-da-sua-feature
   ```

3. Abra uma Pull Request

   * Vá até o repositório oficial da api no GitHub.
   * Clique em **Compare & Pull Request**.
   * Descreva suas alterações com clareza.

A equipe revisará sua PR e dará retorno o mais breve possível.

---

## 💬 Dúvidas

Caso tenha dúvidas, abra uma **Issue** no repositório principal. Estamos felizes em ajudar!

Obrigado por contribuir e ajudar o projeto a crescer! 🙌
