CI/CD Pipeline com GitLab

 Sobre o Projeto

Este projeto demonstra a implementação de uma pipeline de **Integração Contínua (CI)** e **Entrega Contínua (CD)** utilizando o **GitLab CI/CD**.

O objetivo é automatizar o processo de build, testes e deploy de uma aplicação, seguindo boas práticas de DevOps e Infraestrutura como Código (IaC), reduzindo erros manuais e tornando as entregas mais rápidas e confiáveis.

---

 🎯 Objetivos

* Automatizar o processo de build da aplicação.
* Executar validações automaticamente a cada alteração no código.
* Implementar uma pipeline de CI/CD utilizando GitLab.
* Demonstrar conhecimentos em automação de deploy.
* Aplicar boas práticas de versionamento com Git.

---

 Tecnologias Utilizadas

* Git
* GitLab CI/CD
* Docker
* Linux
* Shell Script
* YAML
* Nginx

---

 Estrutura do Projeto

```text
.
├── .gitlab-ci.yml
├── Dockerfile
├── index.html
├── css/
├── js/
└── README.md
```

---

 Pipeline CI/CD

A pipeline é executada automaticamente sempre que um novo commit é enviado para o repositório.

 Fluxo da Pipeline

```text
Commit
   │
   ▼
GitLab Repository
   │
   ▼
GitLab Runner
   │
   ├── Build
   ├── Test
   ├── Docker Build
   └── Deploy
```

---

 Etapas da Pipeline
 🔹 Build

* Validação da estrutura do projeto.
* Preparação do ambiente.

 🔹 Testes

* Execução das verificações configuradas.
* Garantia de integridade antes do deploy.

 🔹 Docker Build

* Construção da imagem Docker da aplicação.
* Geração de uma imagem pronta para execução.

 🔹 Deploy

* Publicação automática da aplicação conforme a configuração da pipeline.

---

 Executando Localmente

Clone o repositório:

```bash
git clone https://github.com/maycon-d/app-cicd-dio.git
```

Acesse a pasta:

```bash
cd app-cicd-dio
```

Construa a imagem Docker:

```bash
docker build -t app-cicd .
```

Execute o container:

```bash
docker run -d -p 8080:80 app-cicd
```

A aplicação ficará disponível em:

```
http://localhost:8080
```

---

## 📸 Demonstração

Adicione aqui imagens ou GIFs mostrando:

* Execução da pipeline no GitLab.
* Build concluído com sucesso.
* Deploy da aplicação.
* Aplicação em funcionamento.

---

 Aprendizados

Durante este projeto foram praticados conceitos importantes de DevOps, como:

* Integração Contínua (CI)
* Entrega Contínua (CD)
* GitLab Runners
* Automação de Build
* Dockerização de aplicações
* Versionamento com Git
* Pipelines em YAML

---

 Próximas Melhorias

* Adicionar testes automatizados.
* Implementar análise estática de código.
* Publicação automática de imagens no Docker Hub.
* Deploy em ambiente Kubernetes.
* Integração com serviços em nuvem (AWS).

---

 Autor

**Maycon Deivison**

Estudante de Análise e Desenvolvimento de Sistemas, com foco em **Cloud Computing**, **DevOps** e **AWS**.

* GitHub: https://github.com/maycon-d
* LinkedIn: www.linkedin.com/in/maycon-deivison


