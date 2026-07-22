# ⚙️ Ansible Automation Platform (AAP) - Projetos

[![Ansible Lint](https://img.shields.io/badge/Ansible-Lint-blue.svg)](https://ansible-lint.readthedocs.io/)
[![AAP Compatible](https://img.shields.io/badge/AAP-Compatible-red.svg)](https://www.redhat.com/en/technologies/management/ansible)

Este repositório armazena todos os Playbooks, Roles, Coleções e Inventários utilizados nos **Projects** do nosso Ansible Automation Platform (AAP). Ele atua como a fonte da verdade (Single Source of Truth) para as minhas automações.

## Estrutura do Repositório

A estrutura deste repositório foi desenhada para facilitar a sincronização nativa com o AAP:

```text
.
├── collections/
│   └── requirements.yml   # Lista de coleções a serem baixadas pelo AAP no Project Sync
├── roles/
│   └── requirements.yml   # Lista de roles externas (Galaxy/Git) para o Project Sync
├── playbooks/             # Playbooks principais (utilizados nos Job Templates)
│   ├── pb_patching.yml
│   └── pb_provisioning.yml
├── inventories/           # Inventários estáticos ou scripts de dynamic inventory
├── group_vars/            # Variáveis globais para grupos de hosts
├── host_vars/             # Variáveis específicas para hosts únicos
└── README.md
```

Durante o Project Sync, o AAP irá ler automaticamente os arquivos collections/requirements.yml e roles/requirements.yml para baixar as dependências necessárias antes da execução dos Job Templates.

## Como adicionar um novo Playbook no AAP:

Crie ou atualize o playbook no diretório playbooks/.

Faça o commit e push para a branch main (ou respectiva branch de ambiente).

No AAP, vá em Projects e sincronize este repositório.

Crie ou atualize um Job Template apontando para o novo playbook.

## Roles
O Ansible Galaxy atua como o "gerenciador de pacotes" do Ansible. É necessário para as roles.

sudo apt install ansible -y

ansible-playbook --syntax-check site.yml