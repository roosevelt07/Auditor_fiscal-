<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0a1a0a,50:1a3a2a,100:2C7A4A&height=160&section=header&text=Auditor%20Fiscal&fontSize=42&fontColor=ffffff&fontAlignY=40&desc=%F0%9F%A7%BE%20An%C3%A1lise%20Tribut%C3%A1ria%20Automatizada%20%7C%20Simples%2C%20Presumido%20e%20Lucro%20Real&descAlignY=65&descSize=14&animation=fadeIn" />

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![React PDF](https://img.shields.io/badge/React_PDF-E74C3C?style=for-the-badge)

</div>

---

> 🔒 **Código-fonte privado** — projeto desenvolvido para a Guerra Contabilidade Ltda. Disponível para apresentação e walkthrough técnico em entrevistas mediante solicitação.

---

## 🧭 Visão Geral

Sistema de **análise financeira e tributária por cliente e competência**. O contador lança as movimentações do mês — entradas, saídas, folha de pagamento e despesas — e o sistema calcula automaticamente os impostos devidos, gera gráficos de faturamento e apuração, e exporta um relatório gerencial completo em PDF para entregar ao cliente.

**Antes:** Cálculo tributário feito manualmente em planilhas, sem histórico centralizado, sem padronização de relatórios e com risco real de erro de apuração.

**Depois:** O contador lança os dados uma vez. O sistema aplica a legislação vigente, apura os tributos por regime, gera gráficos e entrega um PDF completo com capa, demonstrativo e análise anual — pronto para o cliente.

---

## 📈 Resultado

| Métrica | Antes | Depois |
|:---|:---|:---|
| Cálculo de impostos | Manual, em planilha | **Automático, baseado na legislação vigente** |
| Regimes suportados | Um por vez, sem integração | Simples Nacional, Lucro Presumido e Lucro Real |
| Relatório ao cliente | Sem padrão, gerado fora do sistema | PDF completo gerado com um clique |
| Histórico por cliente | Nenhum | Períodos independentes por competência |
| Risco de erro | Alto — cálculo humano | Baixo — motores tributários com regras codificadas |

---

## ⚙️ Como Funciona

```
┌──────────────────────────────────────────────────────────────────┐
│                          CONTADOR                                 │
│                                                                   │
│  Seleciona cliente → Escolhe competência → Lança movimentações   │
└────────────────────────┬─────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                        FRONTEND                                   │
│                                                                   │
│   Next.js + TypeScript + Tailwind CSS                            │
│   Entradas (vendas) → Saídas (compras) → Folha → Despesas        │
└────────────────────────┬─────────────────────────────────────────┘
                          │ API Routes (Next.js)
                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                      MOTOR TRIBUTÁRIO                             │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Simples Nacional (LC 123/2006)                          │    │
│  │  Anexos I-V + Fator R + Sublimites + Segregação         │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Lucro Presumido                                         │    │
│  │  IRPJ + CSLL + PIS + COFINS (percentuais por atividade) │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Lucro Real (RIR/2018 + Lei 10.637/2002)                │    │
│  │  IRPJ + CSLL + PIS/COFINS não-cumulativo + créditos     │    │
│  └─────────────────────────────────────────────────────────┘    │
└────────────────────────┬─────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                       PostgreSQL (Prisma)                         │
│                                                                   │
│   Client → Period → Entry (entradas, saídas, folha, despesas)    │
│   Períodos independentes por cliente e competência               │
└────────────────────────┬─────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                     RELATÓRIO PDF (React PDF)                     │
│                                                                   │
│   Capa → Demonstrativo de Resultados → Apuração Tributária       │
│   Folha de Pagamento → Provisões → Análise Anual (gráficos)      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🧾 Motores Tributários

### Simples Nacional — LC 123/2006

O regime mais complexo de implementar: a alíquota efetiva varia conforme a receita bruta dos últimos 12 meses, o anexo de enquadramento (I a V) e o **Fator R** (relação folha/receita que pode migrar uma empresa do Anexo V para o III).

```
RBT12 (receita bruta 12 meses)
    │
    ├── Identifica Anexo (I-V) por atividade
    ├── Localiza faixa na tabela progressiva
    ├── Calcula alíquota efetiva:
    │       AlíquotaEfetiva = (RBT12 × AlíquotaNominal - PD) / RBT12
    ├── Aplica Fator R (quando aplicável)
    │       FatorR = FolhaPagamento12m / RBT12
    │       FatorR ≥ 28% → Anexo III | FatorR < 28% → Anexo V
    └── Segrega receitas com ICMS-ST e PIS/COFINS monofásico
        (já recolhidos por terceiros — não entram na base do DAS)
```

### Lucro Presumido

Percentuais de presunção aplicados sobre a receita bruta por tipo de atividade, seguidos de alíquotas fixas de IRPJ, CSLL, PIS e COFINS.

### Lucro Real — RIR/2018 + Lei 10.637/2002

PIS e COFINS no regime não-cumulativo com apuração de créditos sobre entradas elegíveis. IRPJ e CSLL sobre o lucro ajustado com adições e exclusões do LALUR.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia | Responsabilidade |
|:---|:---|:---|
| Frontend + Backend | **Next.js** + TypeScript | SPA + API Routes integradas |
| ORM | **Prisma** | Modelagem relacional + migrations |
| Banco | **PostgreSQL** | Persistência de clientes, períodos e lançamentos |
| Estilo | **Tailwind CSS** | Interface responsiva |
| PDF | **React PDF** | Geração de relatório gerencial estruturado |
| Gráficos | **Recharts** | Faturamento e carga tributária mês a mês |

---

## 🏗️ Decisões Arquiteturais

### Por que um motor por regime em vez de lógica unificada?
Simples Nacional, Lucro Presumido e Lucro Real têm bases de cálculo, tabelas e regras completamente distintas — a LC 123/2006 e o RIR/2018 são diplomas legais independentes. Um motor unificado criaria acoplamento frágil entre regras que mudam em momentos diferentes. Cada motor é um módulo isolado com sua própria lógica, testável de forma independente.

### Por que segregar receitas no Simples Nacional?
Receitas com **ICMS-ST** (substituição tributária) e **PIS/COFINS monofásico** já têm tributos recolhidos pelo fornecedor na cadeia. Incluí-las na base do DAS geraria bitributação — um erro real e comum em cálculos manuais. O sistema identifica e exclui automaticamente essas receitas antes de calcular a alíquota efetiva.

### Por que períodos independentes por cliente?
Cada competência tem seus próprios lançamentos, alíquotas e resultados. Compartilhar dados entre períodos criaria risco de contaminação — uma correção em janeiro afetaria o fechamento de fevereiro. Períodos isolados garantem que cada apuração é auditável e imutável após fechamento.

### Por que React PDF em vez de geração server-side?
O relatório é uma composição de tabelas, gráficos e texto estruturado — componentes React renderizando diretamente em PDF via `@react-pdf/renderer` eliminam a necessidade de um servidor de renderização separado, mantendo o layout consistente com a interface e permitindo pré-visualização no navegador antes da geração final.

---

## 🗃️ Modelo de Dados

```
Client
  └── Period (competência: mês/ano + regime tributário)
        ├── Entry tipo ENTRADA   (vendas por CFOP/atividade)
        ├── Entry tipo SAIDA     (compras com tipo tributação)
        ├── Entry tipo FOLHA     (salários, encargos, pró-labore)
        └── Entry tipo DESPESA   (despesas operacionais dedutíveis)

           └── Motor Tributário consome os dados do Period
                └── Apuração → PDF → entregue ao cliente
```

---

## 📄 Relatório Gerencial (PDF)

O PDF gerado contém:

- **Capa** — cliente, regime tributário, competência e logotipo do escritório
- **Demonstrativo de Resultados** — faturamento bruto, deduções, resultado líquido
- **Apuração Tributária** — detalhamento de cada tributo com base de cálculo e alíquota
- **Folha de Pagamento** — salários, encargos (INSS, FGTS, férias, 13º) e pró-labore
- **Provisões** — valores provisionados para obrigações futuras
- **Análise Anual** — gráficos de faturamento e carga tributária mês a mês (Recharts → PDF)

---

## 📁 Estrutura do Projeto

```
auditor-fiscal/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/                # API Routes (lançamentos, apuração, PDF)
│   │   └── (dashboard)/        # Páginas autenticadas
│   ├── lib/
│   │   ├── tributario/
│   │   │   ├── simples.ts      # Motor Simples Nacional (LC 123/2006)
│   │   │   ├── presumido.ts    # Motor Lucro Presumido
│   │   │   └── real.ts         # Motor Lucro Real (RIR/2018)
│   │   ├── relatorios/
│   │   │   └── coletarDados.ts # Agregação de dados para o PDF
│   │   ├── auth.ts             # Autenticação JWT
│   │   ├── cnpj.ts             # Validação e formatação de CNPJ
│   │   └── validacao.ts        # Validações de domínio fiscal
│   └── components/             # UI: Dashboard, Lançamentos, Gráficos, PDF
├── prisma/
│   └── schema.prisma           # Client, Period, Entry
└── README.md
```

---

## 👤 Autor

**Roosevelt Bispo** — Engenheiro de Software | Python · TypeScript · IA & Automação

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/roosevelt-bispo)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/roosevelt07)

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2C7A4A,50:1a3a2a,100:0a1a0a&height=80&section=footer&animation=fadeIn" />
</div>
