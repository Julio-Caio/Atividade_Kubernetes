**Nome**: Júlio Caio Rodrigues dos Santos
**Matricula**: 20231380016

<hr>

A arquitetura desse projeto forma um **ecossistema Kubernetes**, no qual cada parte da aplicação — frontend, backend e banco — opera de forma desacoplada, resiliente e escalável. A seguir está uma descrição clara e direta de como os componentes se relacionam e porque essa arquitetura representa uma solução profissional para aplicações fullstack.

---

# **1. Arquitetura da Aplicação no Kubernetes**

A aplicação é organizada em três camadas principais (Frontend, Backend e Banco de Dados), e cada uma delas opera dentro de seus próprios recursos Kubernetes. Além disso, há componentes de configuração, segurança, roteamento e persistência que sustentam o funcionamento da plataforma.

---
### **1.1 Frontend (React)**

* Implementado como um **Deployment** com pelo menos duas réplicas.
* Cada réplica executa um container baseado na imagem do React (normalmente servida via NGINX).
* Expõe uma interface web acessível pelo Ingress.
* Possui um **Service ClusterIP**, garantindo descoberta interna dentro do cluster.

---

### **1.2 Backend (Flask)**

* Também executado como **Deployment**, com duas ou mais réplicas para alta disponibilidade.
* Recebe variáveis via **ConfigMap** e credenciais via **Secrets**.
* Se conecta ao PostgreSQL pela rede interna do Kubernetes.
* Expõe uma API REST, que será mapeada no Ingress para o caminho `/api`.
* Possui um **Service ClusterIP**, permitindo que o frontend o acesse de forma estável.

---

### **1.3 Banco de Dados (PostgreSQL)**

* Nele reside a camada de persistência da aplicação.
* Implantado como **StatefulSet**, garantindo identidade fixa e persistência entre recriações de pods.
* Utiliza um **PVC (PersistentVolumeClaim)**, garantindo que os dados não sejam perdidos em reinicializações.
* As credenciais e parâmetros de inicialização vêm de um Secret.
* Disponibilizado internamente via um Service ClusterIP.

---

## **2. Organização por namespaces**

A arquitetura separa responsabilidades:

* **application** → frontend e backend
* **database** → PostgreSQL

Essa divisão melhora:

* isolamento lógico
* segurança
* governança
* facilidade de manutenção

---

## **3. Descoberta, comunicação e rede**

A comunicação entre os serviços ocorre através do DNS interno do Kubernetes.

Exemplo:

```
postgres.database.svc.cluster.local
backend.application.svc.cluster.local
```

Cada componente usa um **Service do tipo ClusterIP**:

* Mantém um IP virtual fixo.
* Distribui requisições entre as réplicas.
* Permite escalabilidade horizontal sem alterar configuração da aplicação.

---

## **4. Roteamento externo via Ingress**

O **IngressController NGINX** atua como o "porteiro" da aplicação:

### Rota **/**

* Envia requisições para o Service do frontend.

### Rota **/api**

* Encaminha ao Service do backend.

Dessa forma, o usuário acessa tudo por um único domínio (ex: `http://localhost`), mas o Kubernetes redireciona as partes corretas para cada serviço.

---

## **5. Configuração e segurança**

### **ConfigMap**

Usado para parâmetros não sensíveis:

* URLs de API
* Hosts e portas
* Nomes de banco

### **Secrets**

Usados para dados sensíveis:

* Usuário e senha do PostgreSQL
* Credenciais de acesso do backend

Separar esses elementos garante:

* segurança
* flexibilidade
* facilidade de versionamento

---

## **6. Persistência de dados**

A arquitetura utiliza:

* **PVC (PersistentVolumeClaim)** para o PostgreSQL.
* O PVC garante armazenamento durável, mesmo que o pod caia ou o cluster reinicie.
* O StatefulSet se encarrega de garantir que o pod do banco sempre volte utilizando o mesmo volume.

---

## **7. Alta Disponibilidade**

Assumida em dois níveis:

### **7.1 Aplicação**

* Frontend e backend rodando com ≥ 2 réplicas.
* O Service distribui requisições entre as réplicas.
* Se um pod falhar, o Kubernetes substitui automaticamente.

### **7.2 Banco**

* Mesmo com apenas 1 réplica por padrão, o StatefulSet garante robustez nos dados.
* Pode ser estendido usando Patroni ou um chart Helm para replicação (opcional).

---

## **8. Fluxo geral da arquitetura**

1. O usuário acessa `http://localhost` no navegador.
2. O IngressController redireciona para o frontend.
3. O frontend envia requisições para `/api` → Ingress → backend.
4. O backend consulta o PostgreSQL via Service interno.
5. O PostgreSQL responde ao backend, que responde ao frontend.
6. O frontend exibe o resultado ao usuário.

---

## Passo a Passo

### Inicializar o cluster

```bash
    cd projeto-k8s-deploy/
    kind create cluster --config kindconfig.yml
```

### Criar namespaces das aplicações e banco

```bash
    kubectl apply -f namespace.yml
```
### Criar o ConfigMap e Secrets

```bash
    kubectl apply -f backend/configmap.yml
```

```bash
    kubectl apply -f database/pvc.yml
    kubectl apply -f database/secret.yml
```

### Aplicar Deployment do Front e Back-end

**Front**:

```bash
    kubectl apply -f frontend/deployment.yml
```

**Back**:

```bash
    kubectl apply -f database/deployment.yml
    kubectl apply -f backend/deployment.yml
```

### Aplicar Regras do Ingress

#### Instalação do NGINX Ingress Controler
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

```bash
    kubectl apply -f ingress/ingress.yml
```