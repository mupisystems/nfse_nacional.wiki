# NFSe Nacional - Python SDK - Wiki

## 📚 Índice

- [Visão Geral](#visão-geral)
- [Instalação](#instalação)
- [Guia de Início Rápido](#guia-de-início-rápido)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Componentes do SDK](#componentes-do-sdk)
- [Exemplos de Uso](#exemplos-de-uso)
- [Validação XSD](#validação-xsd)
- [Assinatura Digital](#assinatura-digital)
- [Comunicação com a API](#comunicação-com-a-api)
- [Tratamento de Erros](#tratamento-de-erros)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)

---

## Visão Geral

O **NFSe Nacional - Python SDK** é uma biblioteca Python que facilita a integração com a API oficial de emissão de Notas Fiscais de Serviço (NFSe) da Nota Nacional. O SDK implementa todo o fluxo necessário para emissão de NFSe, desde a construção do XML até o envio para a API.

### O que o SDK faz?

1. **Constrói o XML do DPS** conforme o schema XSD oficial
2. **Valida o XML** contra o schema XSD antes do envio
3. **Assina digitalmente** o XML com certificado A1 (.pfx)
4. **Envia para a API** da Nota Nacional de forma automatizada

### Características Principais

- ✅ **Conformidade Total**: XML validado contra schema XSD oficial
- ✅ **Assinatura Digital**: Suporte completo a certificados A1
- ✅ **Validação Integrada**: Validação XSD antes do envio
- ✅ **Type Safety**: Código totalmente tipado com type hints
- ✅ **Testes Automatizados**: Suite completa de testes
- ✅ **Documentação Completa**: Exemplos e guias detalhados

---

## Instalação

### Pré-requisitos

- Python 3.8 ou superior
- Certificado digital A1 (.pfx) válido
- Arquivos XSD da especificação (disponíveis em `schemas/`)

### Instalação via pip

```bash
pip install -r requirements.txt
```

### Dependências Principais

- `lxml`: Manipulação de XML
- `xmlschema`: Validação XSD (obrigatório)
- `signxml`: Assinatura digital XML
- `cryptography`: Suporte a certificados
- `requests-pkcs12`: Autenticação via certificado

---

## Guia de Início Rápido

### 1. Configuração Básica

```python
from src.nfse.emissor import NFSeEmissor
from src.nfse.api_client import Ambiente

# Inicializar o emissor
emissor = NFSeEmissor(
    pfx_path="caminho/para/certificado.pfx",
    pfx_password="senha_do_certificado",
    ambiente=Ambiente.PRODUCAO_RESTRITA  # ou Ambiente.PRODUCAO_REAL
)
```

### 2. Criar os Dados

```python
from src.nfse.models import DPS, Prestador, Tomador, Servico
from decimal import Decimal
from datetime import datetime

# Prestador
prestador = Prestador(
    cpf_cnpj="12345678000190",
    inscricao_municipal="123456",
    optante_simples_nacional=True,
    op_simp_nac=3,
    reg_apuracao_sn=1,
    p_tot_trib_sn=Decimal("15.00")
)

# Tomador
tomador = Tomador(
    cpf_cnpj="98765432000100",
    razao_social="Cliente Exemplo Ltda"
)

# Serviço
servico = Servico(
    codigo_servico="1401",
    descricao="Desenvolvimento de software",
    valor_servico=Decimal("1000.00"),
    codigo_municipio="3550308"
)

# DPS
dps = DPS(
    prestador=prestador,
    tomador=tomador,
    servicos=[servico],
    numero_rps="100000000000001",
    serie_rps="00001",
    data_emissao=datetime.now(),
    c_loc_emi="3550308"
)
```

### 3. Emitir a Nota

```python
# Emitir nota fiscal
resultado = emissor.emitir_nota(dps, validate_xml=True)
print(f"Nota emitida: {resultado}")
```

---

## Conceitos Fundamentais

### DPS (Declaração de Prestação de Serviço)

O DPS é o documento base para emissão de NFSe. Ele contém todas as informações necessárias:
- Dados do prestador (emissor)
- Dados do tomador (cliente)
- Dados do serviço prestado
- Informações de tributação
- Valores e descontos

### ID do DPS

O ID do DPS é gerado automaticamente com a seguinte lógica:
```
DPS{cod_municipio}{tipo_inscricao}{cpf_cnpj_emitente}{serie_dps}{numero_dps}
```

Onde:
- `cod_municipio`: Código IBGE do município
- `tipo_inscricao`: 1 (CPF), 2 (CNPJ), 3 (outros)
- `cpf_cnpj_emitente`: CPF/CNPJ sem formatação
- `serie_dps`: Série do RPS
- `numero_dps`: Número do RPS

### Ambientes

O SDK suporta dois ambientes:

- **PRODUCAO_RESTRITA**: Ambiente de testes/homologação
- **PRODUCAO_REAL**: Ambiente de produção

---

## Componentes do SDK

### NFSeEmissor

Classe principal que orquestra todo o fluxo de emissão.

**Métodos principais:**
- `emitir_nota(dps, validate_xml=False)`: Emite uma nota fiscal
- `consultar_nota(numero_nota, codigo_verificacao=None)`: Consulta uma nota
- `cancelar_nota(numero_nota, motivo)`: Cancela uma nota
- `get_certificate_info()`: Retorna informações do certificado

### XMLBuilder

Constrói o XML do DPS conforme o schema XSD.

**Métodos principais:**
- `build_dps_xml(dps, validate=False)`: Constrói o XML
- `validate_xml(xml_string)`: Valida um XML

**Exemplo:**
```python
from src.nfse.xml_builder import XMLBuilder

builder = XMLBuilder(xsd_path="schemas/DPS_v1.00.xsd")
xml = builder.build_dps_xml(dps, validate=True)
```

### XMLSigner

Assina digitalmente o XML com certificado A1.

**Métodos principais:**
- `sign_xml(xml_string, reference_uri=None)`: Assina o XML
- `get_certificate_info()`: Informações do certificado

### APIClient

Cliente HTTP para comunicação com a API.

**Métodos principais:**
- `enviar_dps(xml_dps_assinado)`: Envia o DPS assinado
- `consultar_nota(numero_nota, codigo_verificacao=None)`: Consulta nota
- `cancelar_nota(numero_nota, motivo)`: Cancela nota

### Modelos de Dados

#### DPS
Modelo principal que representa a Declaração de Prestação de Serviço.

**Campos obrigatórios:**
- `prestador`: Dados do prestador
- `servicos`: Lista de serviços (pelo menos um)

**Campos opcionais:**
- `tomador`: Dados do tomador
- `numero_rps`: Número do RPS
- `serie_rps`: Série do RPS
- `data_emissao`: Data de emissão
- `c_loc_emi`: Código IBGE do município emissor

#### Prestador
Dados do prestador de serviços (emissor da nota).

**Campos obrigatórios:**
- `cpf_cnpj`: CPF ou CNPJ (sem formatação)

**Campos opcionais:**
- `inscricao_municipal`: Inscrição municipal
- `razao_social`: Razão social
- `endereco`: Endereço completo
- `telefone`: Telefone
- `email`: E-mail
- `optante_simples_nacional`: Se é optante do Simples Nacional
- `op_simp_nac`: Opção do Simples Nacional (1-Não Optante, 2-MEI, 3-ME/EPP)
- `reg_apuracao_sn`: Regime de apuração no SN
- `p_tot_trib_sn`: Percentual total de tributos no SN

#### Tomador
Dados do tomador de serviços (cliente).

**Campos obrigatórios:**
- `cpf_cnpj`: CPF ou CNPJ (sem formatação)

**Campos opcionais:**
- `razao_social`: Razão social
- `endereco`: Endereço completo
- `telefone`: Telefone
- `email`: E-mail
- `inscricao_municipal`: Inscrição municipal

#### Servico
Dados do serviço prestado.

**Campos obrigatórios:**
- `codigo_servico`: Código do serviço na lista municipal
- `descricao`: Descrição do serviço
- `valor_servico`: Valor do serviço

**Campos opcionais:**
- `valor_deducoes`: Valor das deduções
- `valor_desconto`: Valor do desconto
- `valor_liquido`: Valor líquido
- `iss_retido`: Se o ISSQN é retido
- `codigo_municipio`: Código IBGE do município
- `tributos`: Lista de tributos
- `codigo_nbs`: Código NBS

#### Endereco
Dados de endereço.

**Campos:**
- `logradouro`: Logradouro
- `numero`: Número
- `bairro`: Bairro
- `codigo_municipio`: Código IBGE
- `uf`: Unidade Federativa
- `cep`: CEP
- `codigo_pais`: Código do país (padrão: 1058 - Brasil)

#### Tributo
Informações de tributação.

**Campos:**
- `aliquota`: Alíquota (%)
- `valor`: Valor do imposto
- `base_calculo`: Base de cálculo
- `codigo_tributacao`: Código de tributação municipal
- `descricao`: Descrição do tributo

---

## Exemplos de Uso

### Exemplo 1: Emissão Básica

```python
from src.nfse.emissor import NFSeEmissor
from src.nfse.api_client import Ambiente
from src.nfse.models import DPS, Prestador, Tomador, Servico
from decimal import Decimal
from datetime import datetime

# Configurar emissor
emissor = NFSeEmissor(
    pfx_path="certificado.pfx",
    pfx_password="senha",
    ambiente=Ambiente.PRODUCAO_RESTRITA
)

# Criar DPS
dps = DPS(
    prestador=Prestador(cpf_cnpj="12345678000190"),
    tomador=Tomador(cpf_cnpj="98765432000100"),
    servicos=[Servico(
        codigo_servico="1401",
        descricao="Serviço de TI",
        valor_servico=Decimal("1000.00")
    )],
    c_loc_emi="3550308"
)

# Emitir
resultado = emissor.emitir_nota(dps)
```

### Exemplo 2: Prestador Simples Nacional

```python
prestador = Prestador(
    cpf_cnpj="12345678000190",
    optante_simples_nacional=True,
    op_simp_nac=3,  # ME/EPP
    reg_apuracao_sn=1,
    p_tot_trib_sn=Decimal("15.00")
)
```

### Exemplo 3: Serviço com Tributos

```python
from src.nfse.models import Tributo

tributo = Tributo(
    aliquota=Decimal("5.00"),
    valor=Decimal("50.00"),
    base_calculo=Decimal("1000.00"),
    codigo_tributacao="1401"
)

servico = Servico(
    codigo_servico="1401",
    descricao="Desenvolvimento de software",
    valor_servico=Decimal("1000.00"),
    tributos=[tributo]
)
```

### Exemplo 4: Validação Manual do XML

```python
from src.nfse.xml_builder import XMLBuilder

builder = XMLBuilder(xsd_path="schemas/DPS_v1.00.xsd")
xml = builder.build_dps_xml(dps, validate=False)

# Validar depois
if builder.validate_xml(xml):
    print("XML válido!")
else:
    print("XML inválido!")
```

---

## Validação XSD

### Por que validar?

A validação XSD garante que o XML gerado está conforme a especificação oficial, evitando rejeições pela API.

### Como validar?

```python
# Validação automática durante a construção
xml = builder.build_dps_xml(dps, validate=True)

# Validação manual
is_valid = builder.validate_xml(xml_string)
```

### Erros comuns de validação

1. **Elemento obrigatório ausente**: Verifique se todos os campos obrigatórios foram preenchidos
2. **Tipo de dado incorreto**: Verifique os tipos (string, decimal, data, etc.)
3. **Valor fora do padrão**: Verifique formatos (CPF/CNPJ, CEP, etc.)
4. **Estrutura incorreta**: Verifique a hierarquia dos elementos

### Schema XSD

O SDK usa o schema oficial disponível em `schemas/DPS_v1.00.xsd`. O schema é carregado automaticamente quando você passa o `xsd_path` para o `XMLBuilder`.

---

## Assinatura Digital

### Certificado A1 (.pfx)

O SDK suporta certificados digitais A1 no formato PKCS#12 (.pfx).

### Configuração

```python
emissor = NFSeEmissor(
    pfx_path="caminho/para/certificado.pfx",
    pfx_password="senha_do_certificado",
    ambiente=Ambiente.PRODUCAO_RESTRITA
)
```

### Verificar Certificado

```python
info = emissor.get_certificate_info()
print(f"CN: {info['subject']['CN']}")
print(f"Válido até: {info['not_after']}")
```

### Problemas Comuns

- **Certificado não encontrado**: Verifique o caminho do arquivo
- **Senha incorreta**: Verifique a senha do certificado
- **Certificado expirado**: Renove o certificado
- **Certificado inválido**: Verifique se o certificado está válido

---

## Comunicação com a API

### Autenticação

A autenticação é feita automaticamente via certificado digital. Não é necessário fornecer API keys ou secrets.

### Envio do DPS

O XML é processado antes do envio:
1. Comprimido com gzip
2. Codificado em base64
3. Enviado como JSON: `{"dpsXmlGZipB64": "..."}`

### Resposta da API

A resposta é retornada como dicionário Python:

```python
resultado = emissor.emitir_nota(dps)
# resultado contém os dados da nota emitida
```

### Timeout

O timeout padrão é de 30 segundos. Para alterar, modifique o código do `APIClient`.

---

## Tratamento de Erros

### Erros Comuns

#### ValueError: XML não passou na validação XSD
**Causa**: O XML gerado não está conforme o schema XSD.

**Solução**: 
- Verifique os campos obrigatórios
- Valide o XML manualmente: `builder.validate_xml(xml)`
- Consulte os logs de erro para detalhes

#### ImportError: xmlschema é obrigatório
**Causa**: A biblioteca `xmlschema` não está instalada.

**Solução**: 
```bash
pip install xmlschema
```

#### FileNotFoundError: Certificado não encontrado
**Causa**: O caminho do certificado está incorreto.

**Solução**: Verifique o caminho do arquivo `.pfx`

#### ValueError: Erro ao carregar certificado
**Causa**: Senha incorreta ou certificado inválido.

**Solução**: 
- Verifique a senha do certificado
- Verifique se o certificado está válido

#### Exception: Erro ao enviar DPS para a API
**Causa**: Erro na comunicação com a API.

**Solução**:
- Verifique sua conexão com a internet
- Verifique se o ambiente está correto
- Consulte a mensagem de erro para detalhes

### Exemplo de Tratamento

```python
try:
    resultado = emissor.emitir_nota(dps, validate_xml=True)
    print(f"Nota emitida com sucesso: {resultado}")
except ValueError as e:
    print(f"Erro de validação: {e}")
except FileNotFoundError as e:
    print(f"Certificado não encontrado: {e}")
except Exception as e:
    print(f"Erro inesperado: {e}")
```

---

## FAQ

### P: Posso usar sem certificado digital?
**R**: Não. O certificado digital A1 é obrigatório para assinar o XML e autenticar na API.

### P: Qual a diferença entre PRODUCAO_RESTRITA e PRODUCAO_REAL?
**R**: PRODUCAO_RESTRITA é para testes/homologação. PRODUCAO_REAL é o ambiente de produção.

### P: Preciso validar o XML antes de enviar?
**R**: Não é obrigatório, mas é altamente recomendado. Use `validate_xml=True` para validar automaticamente.

### P: Como saber se o XML está correto?
**R**: Use `builder.validate_xml(xml_string)` ou `build_dps_xml(dps, validate=True)`.

### P: O tomador é obrigatório?
**R**: Não. O tomador é opcional no schema XSD.

### P: Como gerar o ID do DPS manualmente?
**R**: Use `dps.get_id()`. O ID é gerado automaticamente com base nos dados do DPS.

### P: Posso usar CPF ao invés de CNPJ?
**R**: Sim. O SDK suporta tanto CPF quanto CNPJ para prestador e tomador.

### P: Como consultar uma nota já emitida?
**R**: Use `emissor.consultar_nota(numero_nota, codigo_verificacao)`.

### P: O SDK funciona offline?
**R**: Parcialmente. Você pode construir e validar o XML offline, mas precisa de conexão para enviar à API.

---

## Troubleshooting

### Problema: XML não passa na validação

**Soluções:**
1. Verifique se todos os campos obrigatórios estão preenchidos
2. Verifique os tipos de dados (Decimal para valores, string para textos)
3. Verifique os formatos (CPF/CNPJ sem formatação, CEP, etc.)
4. Consulte o schema XSD para entender a estrutura esperada

### Problema: Erro ao carregar certificado

**Soluções:**
1. Verifique se o caminho do arquivo está correto
2. Verifique se a senha está correta
3. Verifique se o certificado não está expirado
4. Teste o certificado em outro software para confirmar que está válido

### Problema: Erro ao enviar para a API

**Soluções:**
1. Verifique sua conexão com a internet
2. Verifique se está usando o ambiente correto
3. Verifique se o certificado está válido e não expirado
4. Consulte os logs de erro para mais detalhes
5. Verifique se o XML foi assinado corretamente

### Problema: Validação XSD falha

**Soluções:**
1. Verifique se o arquivo XSD está no caminho correto
2. Verifique se todos os arquivos XSD relacionados estão presentes
3. Verifique se a versão do schema está correta
4. Tente recarregar o schema: `builder._load_schema(xsd_path)`

---

## Recursos Adicionais

- [Documentação Oficial da Nota Nacional](https://www.gov.br/nfse)
- [Códigos de Tributação Nacional (NBS)](https://www.gov.br/nfse/pt-br/mei-e-demais-empresas/codigos-de-tributacao-nacional-nbs)
- [Códigos IBGE dos Municípios](https://www.ibge.gov.br/explica/codigos-dos-municipios.php)
- [Exemplos de Código](examples/)

---

## Suporte

- 📖 **Documentação**: Consulte o [README.md](README.md)
- 🐛 **Bugs**: Reporte em [Issues](https://github.com/mupisystems/nfse_nacional/issues)
- 💡 **Sugestões**: Abra uma [Issue](https://github.com/mupisystems/nfse_nacional/issues) com a tag `enhancement`
- 📧 **Contato**: [Seu email ou link de contato]

---

**Última atualização**: 2025-01-27


