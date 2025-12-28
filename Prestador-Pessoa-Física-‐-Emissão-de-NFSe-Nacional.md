# Wiki: Prestador Pessoa Física (CPF)

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Diferenças entre CPF e CNPJ](#diferenças-entre-cpf-e-cnpj)
- [Passo a Passo Completo](#passo-a-passo-completo)
- [Campos Obrigatórios](#campos-obrigatórios)
- [Exemplo Completo](#exemplo-completo)
- [Cenários Especiais](#cenários-especiais)
- [Perguntas Frequentes](#perguntas-frequentes)
- [Troubleshooting](#troubleshooting)

---

## Visão Geral

Quando o prestador de serviços é uma **pessoa física** (CPF), há algumas particularidades no preenchimento do DPS que devem ser observadas. Esta página explica detalhadamente como preencher todos os campos necessários para emissão de NFSe com prestador CPF.

### Quando usar esta página?

Use este guia quando:
- ✅ O prestador é uma pessoa física (CPF)
- ✅ Você é um profissional autônomo emitindo nota fiscal
- ✅ Você precisa entender as diferenças entre CPF e CNPJ
- ✅ Você quer um exemplo completo passo a passo

---

## Diferenças entre CPF e CNPJ

### Identificação

| Aspecto | CPF (Pessoa Física) | CNPJ (Pessoa Jurídica) |
|---------|---------------------|------------------------|
| **Campo no XML** | `<CPF>` | `<CNPJ>` |
| **Tamanho** | 11 dígitos | 14 dígitos |
| **Formato** | Sem formatação (apenas números) | Sem formatação (apenas números) |
| **Tipo de Inscrição no ID** | `1` | `2` |
| **Inscrição Municipal** | Opcional | Geralmente obrigatória |
| **Razão Social** | Nome completo | Razão social da empresa |

### Geração do ID do DPS

O ID do DPS é gerado automaticamente e inclui o tipo de inscrição:

```
DPS{cod_municipio}{tipo_inscricao}{cpf_cnpj}{serie_dps}{numero_dps}
```

Para CPF:
- `tipo_inscricao` = `1`
- `cpf_cnpj` = CPF com 11 dígitos (sem formatação). Complete com três zeros à esquerda para totalizar 14 dígitos.

**Exemplo:**
```
DPS3550308100011234567890100001100000000000001
     ^^^^^^^^ ^ ^^^^^^^^^^^ ^^^^^ ^^^^^^^^^^^^
     município| CPF         série  número
             1 (CPF)
```

---

## Passo a Passo Completo

### Passo 1: Configurar o Emissor

```python
from src.nfse.emissor import NFSeEmissor
from src.nfse.api_client import Ambiente

emissor = NFSeEmissor(
    pfx_path="caminho/para/seu/certificado.pfx",
    pfx_password="senha_do_certificado",
    ambiente=Ambiente.PRODUCAO_RESTRITA  # Use PRODUCAO_REAL em produção
)
```

**⚠️ Importante**: O certificado digital deve estar no nome da pessoa física (prestador).

---

### Passo 2: Criar o Prestador (Pessoa Física)

```python
from src.nfse.models import Prestador, Endereco
from decimal import Decimal

# Endereço do prestador (recomendado, mas opcional)
endereco_prestador = Endereco(
    logradouro="Rua das Flores",
    numero="123",
    bairro="Centro",
    codigo_municipio="3550308",  # Código IBGE (São Paulo)
    uf="SP",
    cep="01000-000"
)

# Prestador pessoa física
prestador = Prestador(
    # OBRIGATÓRIO: CPF com 11 dígitos (sem formatação)
    cpf_cnpj="12345678901",  # ⚠️ Apenas números, sem pontos ou traços
    
    # OPCIONAL: Inscrição Municipal (se tiver)
    inscricao_municipal="123456",  # Deixe None se não tiver. Normalmente a inscrição municipal é o próprio CPF.
    
    # OPCIONAL: Nome completo da pessoa física
    razao_social="João da Silva",  # Nome completo
    
    # OPCIONAL: Endereço
    endereco=endereco_prestador,  # Pode ser None (normalmente o endereço não deve ser enviado, pois já está no cadastro da prefeitura)
    
    # OPCIONAL: Contato
    telefone="11999999999",  # DDD + número (sem formatação)
    email="joao.silva@email.com",
    
    # Configuração de Simples Nacional
    # Para pessoa física, geralmente não é optante
    optante_simples_nacional=False,
    op_simp_nac=1,  # 1 = Não Optante (padrão para PF)
    
    # Regime especial de tributação
    reg_esp_trib=0  # 0 = Nenhum (padrão)
)
```

#### Campos do Prestador - Detalhamento

##### `cpf_cnpj` (OBRIGATÓRIO)
- **Tipo**: `str`
- **Formato**: 11 dígitos, sem formatação
- **Exemplo correto**: `"12345678901"`
- **Exemplo incorreto**: `"123.456.789-01"` ❌

##### `inscricao_municipal` (OPCIONAL)
- **Tipo**: `Optional[str]`
- **Quando usar**: Se você tiver inscrição municipal como prestador de serviços
- **Exemplo**: `"123456"` ou `None`

##### `razao_social` (OPCIONAL)
- **Tipo**: `Optional[str]`
- **Recomendado**: Preencher com o nome completo
- **Exemplo**: `"João da Silva"` ou `"Maria Santos"`

##### `endereco` (OPCIONAL)
- **Tipo**: `Optional[Endereco]`
- **Recomendado**: Preencher para facilitar identificação
- **Pode ser**: `None` se não quiser informar

##### `optante_simples_nacional` (OPCIONAL)
- **Tipo**: `bool`
- **Padrão**: `False` (pessoa física geralmente não é optante)
- **Valores possíveis**: `True` ou `False`

##### `op_simp_nac` (OPCIONAL)
- **Tipo**: `int`
- **Valores**:
  - `1` = Não Optante (padrão para PF)
  - `2` = MEI (Microempreendedor Individual)
  - `3` = ME/EPP (geralmente não aplicável para PF)
- **Padrão**: `1`

##### `reg_esp_trib` (OPCIONAL)
- **Tipo**: `int`
- **Valores**:
  - `0` = Nenhum (padrão)
  - `4` - Notário ou Registrador;
  - `5` = Profissional Autônomo
- **Para pessoa física autônoma**: Use `5`

---

### Passo 3: Criar o Tomador

```python
from src.nfse.models import Tomador, Endereco

# Endereço do tomador
endereco_tomador = Endereco(
    logradouro="Avenida Paulista",
    numero="1000",
    bairro="Bela Vista",
    codigo_municipio="3550308",
    uf="SP",
    cep="01310-100"
)

# Tomador (pode ser pessoa física ou jurídica)
tomador = Tomador(
    # OBRIGATÓRIO: CPF ou CNPJ
    cpf_cnpj="98765432000100",  # CNPJ do cliente
    
    # OPCIONAL: Razão social ou nome
    razao_social="Empresa Cliente Ltda",
    
    # OPCIONAL: Endereço
    endereco=endereco_tomador,
    
    # OPCIONAL: Contato
    telefone="11888888888",
    email="contato@cliente.com.br"
)
```

**Nota**: O tomador pode ser pessoa física ou jurídica. O preenchimento é o mesmo.

---

### Passo 4: Criar o Serviço

```python
from src.nfse.models import Servico, Tributo

# Tributo ISSQN (opcional, mas recomendado)
tributo_iss = Tributo(
    aliquota=Decimal("5.00"),  # Alíquota do ISSQN (%)
    valor=Decimal("50.00"),    # Valor do imposto
    base_calculo=Decimal("1000.00"),  # Base de cálculo
    codigo_tributacao="1401",  # Código de tributação municipal
    descricao="ISS"
)

# Serviço prestado
servico = Servico(
    # OBRIGATÓRIO: Código do serviço na lista municipal
    codigo_servico="1401",  # Ver lista do município
    
    # OBRIGATÓRIO: Descrição do serviço
    descricao="Desenvolvimento de software e consultoria em TI",
    
    # OBRIGATÓRIO: Valor do serviço
    valor_servico=Decimal("1000.00"),
    
    # OPCIONAL: Valores adicionais
    valor_deducoes=Decimal("0.00"),  # Deduções permitidas
    valor_desconto=Decimal("0.00"),  # Descontos incondicionais
    valor_liquido=Decimal("1000.00"),  # Valor líquido
    
    # OPCIONAL: Tributação
    iss_retido=False,  # True se o ISSQN for retido na fonte
    codigo_municipio="3550308",  # Código IBGE do município de prestação
    tributos=[tributo_iss],  # Lista de tributos
    
    # OPCIONAL: Código NBS
    codigo_nbs="111032100"  # Código NBS (Nomenclatura Brasileira de Serviços)
)
```

#### Campos do Serviço - Detalhamento

##### `codigo_servico` (OBRIGATÓRIO)
- **Tipo**: `str`
- **Onde encontrar**: Lista de serviços do município
- **Exemplo**: `"1401"` (Desenvolvimento de software)

##### `descricao` (OBRIGATÓRIO)
- **Tipo**: `str`
- **Recomendação**: Seja descritivo e claro
- **Exemplo**: `"Desenvolvimento de software e consultoria em TI"`

##### `valor_servico` (OBRIGATÓRIO)
- **Tipo**: `Decimal`
- **Formato**: Use `Decimal` para precisão
- **Exemplo**: `Decimal("1000.00")`

##### `codigo_municipio` (OPCIONAL mas RECOMENDADO)
- **Tipo**: `Optional[str]`
- **Formato**: Código IBGE com 7 dígitos
- **Onde encontrar**: [IBGE - Códigos dos Municípios](https://www.ibge.gov.br/explica/codigos-dos-municipios.php)
- **Exemplo**: `"3550308"` (São Paulo)

##### `codigo_nbs` (OPCIONAL)
- **Tipo**: `Optional[str]`
- **O que é**: Código da Nomenclatura Brasileira de Serviços
- **Onde encontrar**: [NBS - Anexo I](https://www.gov.br/mdic/pt-br/images/REPOSITORIO/scs/decos/NBS/Anexoa_Ia_NBSa_2.0a_coma_alteraa_esa_6.12.18.pdf)

---

### Passo 5: Criar o DPS

```python
from src.nfse.models import DPS
from datetime import datetime

dps = DPS(
    # OBRIGATÓRIO: Prestador (pessoa física)
    prestador=prestador,
    
    # OPCIONAL: Tomador
    tomador=tomador,  # Pode ser None
    
    # OBRIGATÓRIO: Lista de serviços (pelo menos um)
    servicos=[servico],
    
    # OPCIONAL: Identificação do RPS
    numero_rps="100000000000001",  # Número do RPS
    serie_rps="00001",  # Série do RPS
    
    # OPCIONAL: Data de emissão
    data_emissao=datetime.now(),
    
    # OBRIGATÓRIO para gerar ID: Código do município emissor
    c_loc_emi="3550308",  # Código IBGE do município onde a nota será emitida
    
    # OPCIONAL: Configurações
    natureza_operacao=1,  # 1 = Tributação no município
    optante_simples_nacional=False,  # Deve ser igual ao prestador
    incentivador_cultural=False
)
```

#### Campos do DPS - Detalhamento

##### `c_loc_emi` (OBRIGATÓRIO para gerar ID)
- **Tipo**: `Optional[str]`
- **O que é**: Código IBGE do município onde a nota será emitida
- **Formato**: 7 dígitos
- **Exemplo**: `"3550308"` (São Paulo)
- **⚠️ Importante**: Necessário para gerar o ID do DPS

##### `numero_rps` (OPCIONAL)
- **Tipo**: `Optional[str]`
- **O que é**: Número do Recibo de Prestação de Serviço
- **Recomendação**: Use uma numeração sequencial
- **Exemplo**: `"100000000000001"`

##### `serie_rps` (OPCIONAL)
- **Tipo**: `Optional[str]`
- **O que é**: Série do RPS
- **Padrão comum**: `"00001"` ou `"NF"`
- **Exemplo**: `"00001"`

##### `natureza_operacao` (OPCIONAL)
- **Tipo**: `int`
- **Valores**:
  - `1` = Tributação no município
  - `2` = Tributação fora do município
- **Padrão**: `1`

---

### Passo 6: Verificar o ID Gerado

```python
# O ID é gerado automaticamente
dps_id = dps.get_id()
print(f"ID do DPS: {dps_id}")

# Para CPF, o ID terá o formato:
# DPS{cod_municipio}1{cpf}{serie}{numero}
# Exemplo: DPS3550308111234567890100001100000000000001
```

**Verificação**:
- ✅ Deve começar com `DPS`
- ✅ Deve conter o código do município
- ✅ Deve conter `1` (indicando CPF)
- ✅ Deve conter o CPF completo
- ✅ Deve conter a série e número do RPS

---

### Passo 7: Emitir a Nota Fiscal

```python
# Emitir com validação XSD
resultado = emissor.emitir_nota(dps, validate_xml=True)

print(f"Nota emitida com sucesso!")
print(f"Resultado: {resultado}")
```

**O que acontece internamente**:
1. ✅ Constrói o XML do DPS
2. ✅ Valida o XML contra o schema XSD (se `validate_xml=True`)
3. ✅ Assina o XML com o certificado digital
4. ✅ Comprime e codifica o XML (gzip + base64)
5. ✅ Envia para a API da Nota Nacional

---

## Campos Obrigatórios

### Para Prestador Pessoa Física

| Campo | Obrigatório | Tipo | Observações |
|-------|-------------|------|-------------|
| `cpf_cnpj` | ✅ SIM | `str` | 11 dígitos, sem formatação |
| `inscricao_municipal` | ❌ NÃO | `Optional[str]` | Se tiver |
| `razao_social` | ❌ NÃO | `Optional[str]` | Recomendado preencher |
| `endereco` | ❌ NÃO | `Optional[Endereco]` | Recomendado preencher |
| `telefone` | ❌ NÃO | `Optional[str]` | Recomendado preencher |
| `email` | ❌ NÃO | `Optional[str]` | Recomendado preencher |
| `optante_simples_nacional` | ❌ NÃO | `bool` | Padrão: `False` |
| `op_simp_nac` | ❌ NÃO | `int` | Padrão: `1` (Não Optante) |
| `reg_esp_trib` | ❌ NÃO | `int` | Use `5` para Profissional Autônomo |

### Para DPS

| Campo | Obrigatório | Tipo | Observações |
|-------|-------------|------|-------------|
| `prestador` | ✅ SIM | `Prestador` | Prestador pessoa física |
| `servicos` | ✅ SIM | `List[Servico]` | Pelo menos um serviço |
| `tomador` | ❌ NÃO | `Optional[Tomador]` | Recomendado preencher |
| `c_loc_emi` | ⚠️ SIM* | `Optional[str]` | *Obrigatório para gerar ID |
| `numero_rps` | ❌ NÃO | `Optional[str]` | Recomendado preencher |
| `serie_rps` | ❌ NÃO | `Optional[str]` | Recomendado preencher |
| `data_emissao` | ❌ NÃO | `Optional[datetime]` | Recomendado preencher |

---

## Exemplo Completo

```python
"""
Exemplo completo: Emissão de NFSe com Prestador Pessoa Física
"""

from src.nfse.emissor import NFSeEmissor
from src.nfse.api_client import Ambiente
from src.nfse.models import (
    DPS, Prestador, Tomador, Servico, Endereco, Tributo
)
from decimal import Decimal
from datetime import datetime
import os

# ========================================================================
# 1. CONFIGURAÇÃO DO EMISSOR
# ========================================================================
emissor = NFSeEmissor(
    pfx_path=os.getenv("PFX_PATH", "certificado.pfx"),
    pfx_password=os.getenv("PFX_PASSWORD", "senha"),
    ambiente=Ambiente.PRODUCAO_RESTRITA
)

# ========================================================================
# 2. PRESTADOR (PESSOA FÍSICA)
# ========================================================================
endereco_prestador = Endereco(
    logradouro="Rua das Flores",
    numero="123",
    bairro="Centro",
    codigo_municipio="3550308",  # São Paulo
    uf="SP",
    cep="01000-000"
)

prestador = Prestador(
    # OBRIGATÓRIO: CPF com 11 dígitos
    cpf_cnpj="12345678901",
    
    # OPCIONAL: Dados complementares
    inscricao_municipal=None,  # Não tem IM
    razao_social="João da Silva",
    endereco=endereco_prestador,
    telefone="11999999999",
    email="joao.silva@email.com",
    
    # Configuração: Não optante do Simples Nacional
    optante_simples_nacional=False,
    op_simp_nac=1,  # Não Optante
    
    # Profissional Autônomo
    reg_esp_trib=5
)

# ========================================================================
# 3. TOMADOR
# ========================================================================
endereco_tomador = Endereco(
    logradouro="Avenida Paulista",
    numero="1000",
    bairro="Bela Vista",
    codigo_municipio="3550308",
    uf="SP",
    cep="01310-100"
)

tomador = Tomador(
    cpf_cnpj="98765432000100",  # CNPJ do cliente
    razao_social="Empresa Cliente Ltda",
    endereco=endereco_tomador,
    telefone="11888888888",
    email="contato@cliente.com.br"
)

# ========================================================================
# 4. SERVIÇO
# ========================================================================
tributo_iss = Tributo(
    aliquota=Decimal("5.00"),
    valor=Decimal("50.00"),
    base_calculo=Decimal("1000.00"),
    codigo_tributacao="1401",
    descricao="ISS"
)

servico = Servico(
    codigo_servico="1401",
    descricao="Desenvolvimento de software e consultoria em TI",
    valor_servico=Decimal("1000.00"),
    valor_deducoes=Decimal("0.00"),
    valor_desconto=Decimal("0.00"),
    valor_liquido=Decimal("1000.00"),
    iss_retido=False,
    codigo_municipio="3550308",
    tributos=[tributo_iss],
    codigo_nbs="111032100"
)

# ========================================================================
# 5. DPS
# ========================================================================
dps = DPS(
    prestador=prestador,
    tomador=tomador,
    servicos=[servico],
    numero_rps="100000000000001",
    serie_rps="00001",
    data_emissao=datetime.now(),
    c_loc_emi="3550308",  # Obrigatório para gerar ID
    natureza_operacao=1,
    optante_simples_nacional=False,
    incentivador_cultural=False
)

# Verificar ID gerado
print(f"ID do DPS: {dps.get_id()}")

# ========================================================================
# 6. EMITIR NOTA
# ========================================================================
try:
    resultado = emissor.emitir_nota(dps, validate_xml=True)
    print("✅ Nota emitida com sucesso!")
    print(f"Resultado: {resultado}")
except ValueError as e:
    print(f"❌ Erro de validação: {e}")
except Exception as e:
    print(f"❌ Erro ao emitir nota: {e}")
```

---

## Cenários Especiais

### Cenário 1: Profissional Autônomo

Se você é um profissional autônomo (advogado, médico, contador, etc.):

```python
prestador = Prestador(
    cpf_cnpj="12345678901",
    razao_social="Dr. João da Silva",
    optante_simples_nacional=False,
    op_simp_nac=1,
    reg_esp_trib=5  # ⚠️ Profissional Autônomo
)
```

### Cenário 2: MEI (Microempreendedor Individual)

Se você é MEI:

```python
prestador = Prestador(
    cpf_cnpj="12345678901",
    razao_social="João da Silva",
    optante_simples_nacional=True,
    op_simp_nac=2,  # ⚠️ MEI
    reg_apuracao_sn=1,
    p_tot_trib_sn=Decimal("6.00")  # Percentual do MEI
)
```

### Cenário 3: Sem Inscrição Municipal

Se você não tem inscrição municipal:

```python
prestador = Prestador(
    cpf_cnpj="12345678901",
    inscricao_municipal=None,  # ⚠️ None se não tiver
    razao_social="João da Silva"
)
```

### Cenário 4: Tomador também é Pessoa Física

Se o cliente também é pessoa física:

```python
tomador = Tomador(
    cpf_cnpj="98765432100",  # CPF do cliente
    razao_social="Maria Santos"  # Nome completo
)
```

---

## Perguntas Frequentes

### P: Preciso ter inscrição municipal para emitir nota como pessoa física?
**R**: Depende do município. Alguns exigem, outros não. Consulte a legislação municipal.

### P: Posso ser MEI e emitir nota como pessoa física?
**R**: Sim. Use `op_simp_nac=2` e configure os campos do Simples Nacional.

### P: O certificado digital deve estar no meu nome?
**R**: Sim. O certificado A1 (.pfx deve estar no nome da pessoa física que está emitindo a nota.

### P: Como saber se sou profissional autônomo?
**R**: Se você presta serviços sem vínculo empregatício e não tem empresa, você é profissional autônomo. Use `reg_esp_trib=5`.

### P: Posso emitir nota sem tomador?
**R**: Sim, o tomador é opcional no schema XSD. Mas é recomendado preencher.

### P: O ID do DPS muda se eu usar CPF ao invés de CNPJ?
**R**: Sim. O tipo de inscrição no ID será `1` (CPF) ao invés de `2` (CNPJ).

---

## Troubleshooting

### Problema: Erro "CPF/CNPJ do prestador deve ter 11 ou 14 dígitos"

**Causa**: O CPF está com formatação ou tem número incorreto de dígitos.

**Solução**:
```python
# ❌ ERRADO
cpf_cnpj="123.456.789-01"

# ✅ CORRETO
cpf_cnpj="12345678901"  # Apenas números, 11 dígitos
```

### Problema: ID do DPS não contém o tipo de inscrição correto

**Causa**: O CPF não tem exatamente 11 dígitos.

**Solução**: Verifique se o CPF tem 11 dígitos:
```python
cpf = prestador.cpf_cnpj
assert len(cpf) == 11, f"CPF deve ter 11 dígitos, encontrado {len(cpf)}"
```

### Problema: Erro ao validar XML - campo obrigatório ausente

**Causa**: Algum campo obrigatório não foi preenchido.

**Solução**: Verifique:
- ✅ `cpf_cnpj` do prestador está preenchido
- ✅ `codigo_servico` do serviço está preenchido
- ✅ `descricao` do serviço está preenchida
- ✅ `valor_servico` está preenchido
- ✅ `c_loc_emi` está preenchido (para gerar ID)

### Problema: Certificado não funciona

**Causa**: O certificado pode não estar no nome da pessoa física.

**Solução**: 
- Verifique se o certificado está no nome correto
- Verifique se a senha está correta
- Verifique se o certificado não está expirado

---

## Recursos Adicionais

- [Guia Principal do SDK](README.md)
- [Wiki Completa](WIKI.md)
- [Exemplo Básico](examples/exemplo_basico.py)
- [Códigos IBGE](https://www.ibge.gov.br/explica/codigos-dos-municipios.php)
- [Códigos de Tributação](https://www.gov.br/nfse/pt-br/mei-e-demais-empresas/codigos-de-tributacao-nacional-nbs)

---

**Última atualização**: 2025-01-27

