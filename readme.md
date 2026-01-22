# Segurança em Containers Docker — Logs de Auditoria (Trivy)

Este repositório constitui um **material suplementar** do Trabalho de Conclusão de Curso (TCC) apresentado ao **Instituto Federal da Paraíba (IFPB)**, Campus **João Pessoa**, como requisito parcial para a obtenção do grau de **Tecnóloga em Redes de Computadores**.

O conteúdo aqui disponibilizado tem caráter **técnico e científico**, servindo como base empírica para as análises quantitativas e comparativas discutidas no **Capítulo 4** do trabalho escrito.

---

## 📌 Objetivo

Devido ao elevado volume de informações geradas pelas ferramentas automatizadas de escaneamento de segurança, este repositório foi criado com o objetivo de **armazenar os relatórios brutos (logs)** resultantes das varreduras realizadas com a ferramenta **Trivy**.

Os dados aqui contidos permitem:

* A verificação da **quantidade total de vulnerabilidades** identificadas;
* A análise por **nível de severidade** (CRITICAL, HIGH, MEDIUM e LOW);
* A comparação entre imagens de containers **antes e após** a aplicação de boas práticas de segurança em Dockerfiles;
* A validação dos resultados apresentados no corpo do TCC.

---

## 📂 Conteúdo dos Logs

Os arquivos disponibilizados neste repositório contêm a listagem completa de **vulnerabilidades (CVEs)**, **bibliotecas afetadas** e seus respectivos **níveis de severidade**, identificados no cenário experimental proposto.

### 📄 Arquivos

* **resultado_trivy_original.txt**
  Relatório gerado a partir da análise de uma imagem Docker baseada em **Debian 11.5**, **antes** da aplicação de correções estruturais.

  * Total de Vulnerabilidades: **6.017**
  * Vulnerabilidades Críticas (CRITICAL): **434**

* **resultado_trivy_corrigido.txt**
  Relatório obtido após a aplicação de **boas práticas de configuração**, **otimização do Dockerfile** e **redução de pacotes desnecessários**.

  * Total de Vulnerabilidades: **5.964**
  * Resultado observado: **redução global de vulnerabilidades**, evidenciando mitigações estruturais no processo de construção da imagem.

---

## 🛠️ Especificações da Análise

* **Ferramenta utilizada:** Trivy v0.50.48

* **Metodologia:**

  * Scan de imagens de containers Docker;
  * Identificação de vulnerabilidades conhecidas (CVEs);
  * Detecção de pacotes desatualizados;
  * Análise de possíveis exposições de segredos.

* **Base de dados:**

  * Base oficial do **Trivy**, atualizada automaticamente em tempo de execução durante as análises.

---

## 📊 Resumo Executivo dos Resultados

A tabela a seguir apresenta uma **síntese comparativa** entre os resultados obtidos antes e após as correções aplicadas à imagem Docker analisada:

| Severidade | Imagem Original | Imagem Corrigida | Redução Absoluta |
| ---------- | --------------- | ---------------- | ---------------- |
| CRITICAL   | 434             | 432              | -1               |
| HIGH       | 1.285           | 1.279            | -6               |
| MEDIUM     | 3.840           | 3.832            | -8               |
| LOW        | 832             | 794              | -38              |
| **TOTAL**  | **6.017**       | **5.964**        | **-53**          |

> Tabela síntese elaborada com base nos relatórios brutos disponíveis neste repositório.

---

## 👩‍🎓 Autoria

**Autora:** Amanda Laryssa Rodrigues de Mattos
**Instituição:** Instituto Federal da Paraíba (IFPB)
**Curso:** Tecnologia em Redes de Computadores

---

## 📎 Observação Final

Os logs disponibilizados neste repositório têm finalidade **acadêmica**, sendo utilizados exclusivamente para **análise científica**, **reprodutibilidade dos experimentos** e **validação dos resultados apresentados no TCC**.
