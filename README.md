# 💻 Laboratório de Manutenção & Documentação de Incidentes | Acer Aspire E15

![Foco](https://img.shields.io/badge/Foco-Suporte_T%C3%A9cnico_%7C_Infraestrutura-blue)

## 📌 Visão Geral do Repositório

Este repositório funciona como uma **Base de Conhecimento Técnica (Knowledge Base)** centrada na análise, diagnóstico e manutenção do notebook **Acer Aspire E 15 (E5-573G-74Q5)**. Portanto, conterá apenas **operações e incidentes** deste equipamento em específico.

O objetivo principal é documentar a resolução de falhas de hardware, manutenção preventiva e upgrades de componentes utilizando uma metodologia estruturada de **isolamento de causa raiz**, servindo tanto como documentação de portfólio profissional quanto como guia de consulta pública.

<div align="center">
  <br />
  <img
    src="./images/01-laptop.jpg"
    alt="O notebook visto de frente"
    width="650"
  />
  <br />
  <sub>O notebook.</sub>
  <p>&nbsp;</p>
</div>

## 🛠️ Especificações Técnicas do Equipamento

<details>
<summary>🔍 Clique para expandir as especificações de hardware da bancada</summary>

| Componente | Especificação |
| :--- | :--- |
| **Modelo** | Acer Aspire E15 (E5-573G-74Q5) |
| **Processador** | Intel Core i7-5500U (5ª Geração) |
| **Memória RAM** | 8GB DDR3L 1600MHz |
| **Armazenamento Padrão** | HD 1TB SATA III |
| **Gráficos Integrados / Dedicados** | Intel HD Graphics 5500 / NVIDIA GeForce 920M 2GB |
| **Sistema Operacional** | Windows 10 64 bits |

</details>

---

## 🗂️ Padrão de Nomenclatura da Base de Conhecimento

Cada artigo deste repositório segue um identificador único no formato **`KB-[CAT]-AAAAMM-NN`**.

| Componente | Significado | Descrição |
| --- | --- | --- |
| **`KB`** | Prefixo padrão | Identifica o documento como um artigo da Base de Conhecimento (*Knowledge Base*). |
| **`[CAT]`** | Categoria técnica | Sigla da categoria associada à melhoria ou **causa raiz** do incidente (`UPG`,`HW`, `FW`, `OS`, `NET`, `SEC`). |
| **`AAAAMM`** | Ano e mês | Ano (4 dígitos) e mês (2 dígitos) de criação do registro (ex.: `202607` para julho de 2026). |
| **`NN`** | Sequencial | Número sequencial de 2 dígitos (`01`, `02`...) dentro da mesma categoria e mês, evitando colisões de código. |

### Detalhamento das Categorias (`[CAT]`)

| Sigla | Categoria | Escopo |
| --- | --- | --- |
| **`UPG`**	| Upgrade / Melhoria Planejada	| Aprimoramento por substituição/adição de peça/software. |
| **`HW`** | Hardware | Componentes físicos (bateria, fonte, memória, armazenamento e refrigeração). |
| **`FW`** | Firmware / Boot | Configurações de BIOS/UEFI, POST, tabelas de partição (MBR/GPT) e inicialização. |
| **`OS`** | Sistema Operacional | Windows/Linux, ferramentas de linha de comando (CLI), drivers, serviços e registro. |
| **`NET`** | Redes | Conectividade Wi-Fi/Ethernet, TCP/IP, DNS, DHCP e diagnóstico de rede. |
| **`SEC`** | Segurança | Medidas de proteção preventiva, controle de acesso, políticas locais, integridade de dados etc. |

> [!NOTE]
> **`UPG`** indica todos os procedimentos que **não são incidentes**, ou seja, não havia interrupção ou redução na qualidade do equipamento, mas se realizou uma operação focando em sua melhoria.

> **Exemplo prático:** O código **`KB-HW-202607-01`** representa o **1º artigo** de incidente da categoria **Hardware (`HW`)** criado em **julho de 2026 (`202607`)** (pasta: `kb-hw-202607-01/`).



## 📂 Índice de Incidentes & Operações

Abaixo está o registro de intervenções técnicas organizadas por subpastas. Cada incidente / operação contém um relatório técnico detalhado em página única.

| ID | Incidente / Operação | Categoria | Status | Link da Documentação |
| :---: | :--- | :--- | :---: | :---: |
| **KB-HW-202607-01** | Falha de bateria e inicialização | Hardware | 🟢 Concluído | [Processo de resolução](./KB-HW-202607-01/troubleshooting-process.md)[^1] // [KB-HW-202607-01](./KB-HW-202607-01/knowledge-base.md) |

## 📋 Backlog Técnico & Manutenções Planejadas

Pendências e melhorias programadas para o ciclo de vida do equipamento:

| Código Previsto | Tipo | Descrição / Escopo | Origem | Status |
| :--- | :--- | :--- | :--- | :--- |
| **KB-HW-????-??** | Incidente / Preventiva | **Inspeção e testes no circuito responsável por preservar as configurações do modo de inicialização e a hora do BIOS/UEFI:** Falha na retenção das configurações do BIOS/UEFI e relógio (RTC) somente pela pilha CR2032, quando a bateria principal está desconectada. | Identificado em `KB-HW-202607-01` | 🟡 Pendente |
| **KB-UPG-????-??** | Upgrade | **Migração de armazenamento (HDD → SSD):** Substituição do disco mecânico de 1 TB por SSD SATA III e instalação limpa do sistema. | Planejamento do ativo | 🟡 Pendente |



## 🔗 Mídias e Contato Profissional

- 📺 **Playlist de Portfólio (YouTube):** https://www.youtube.com/playlist?list=PLDxAX6iHRsUk

- 📁 **Repositório de Projetos:** [Voltar para a lista de projetos do GitHub](https://github.com/brenobergman?tab=repositories)


<!-- 
=============================================
============= Notas de rodapé =============== 
=============================================
-->

[^1]: Processo de resolução incluído em específico ao incidente KB-HW-202607-01 **em específico** para mostrar o processo de resolução recomendado no curso da Cisco Networking Academy, *"IT Customer Support Basics"*.