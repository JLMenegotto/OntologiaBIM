---
type: NBR15965_0M
título: Arquivo de consulta do tema NBR15965_0M
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 17/12/2026 9:59:01
---
```yaml

Ontologia:
  Informação:
          DataHora: "17/12/2026 9:58:00"
          Projeto-Cidade: "Rio de Janeiro"
          Projeto-Endereço: "Athos da Silveira Ramos 149"
          Projeto-Prédio: "Centro de Tecnologia"
          Projeto-Tipo: "Universidade"
          Projeto-Organização: "Escola Politécnica da UFRJ"
          Autor: "Prof. José Luis Menegotto - DEG/POLI/UFRJ"

  Classes:
  Individuos:
    - Indivíduo:
        nome: G_Erro.01
        classe: Erro
        Fatos:
          descrição: "A classe Erro é utilizada para incorporar um erro não tipificado na ontologia. O prefixo G_ indica que é um indivíduo de domínio Geral."

    - Indivíduo:
        nome: G_Rio.Sirgas
        classe: Geo.CRS
        Fatos:
          descrição: "Sistema (CRS) oficial adotado pelo Instituto Pereira Passos - IPP, Prefeitura do Rio e IBGE. Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC). Rio de Janeiro = EPSG:31983 - SIRGAS 2000 / UTM zone 23S"

    - Indivíduo:
        nome: G_Rio.WGS84
        classe: Geo.CRS
        Fatos:
          descrição: "Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC). Rio de Janeiro = EPSG:4674 - WGS 84 (Coordenadas geográficas globais; padrão de GPS e GeoJSON)."

    - Indivíduo:
        nome: G_Rio.UTM
        classe: Geo.CRS
        Fatos:
          descrição: "Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC). Rio de Janeiro = EPSG:4326 - WGS 84 / Pseudo-Mercator (Usado em Google Maps, OpenStreetMap e mapas web)."

    - Indivíduo:
        nome: IDS_NACIONAL
        classe: BIMBR.Especificações
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para administração publica."

    - Indivíduo:
        nome: NAT_F
        classe: BIMBR.Glossário
        Fatos:
          sigla: "F"
          significado: "Define que é Fixo."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: NAT_P
        classe: BIMBR.Glossário
        Fatos:
          sigla: "P"
          significado: "Define que é Parametrizável."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: NAT_C
        classe: BIMBR.Glossário
        Fatos:
          sigla: "C"
          significado: "Define que é Condicional."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: VER_A
        classe: BIMBR.Glossário
        Fatos:
          sigla: "A"
          significado: "Define que a verificação é Automatizada."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: VER_G
        classe: BIMBR.Glossário
        Fatos:
          sigla: "G"
          significado: "Define que a verificação é Geométrica e de coordenação."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: VER_T
        classe: BIMBR.Glossário
        Fatos:
          sigla: "T"
          significado: "Define que a verificação é Técnica e documental."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: VER_NA
        classe: BIMBR.Glossário
        Fatos:
          sigla: "Na"
          significado: "Define que a verificação é Não se aplica."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: RES_PR
        classe: BIMBR.Glossário
        Fatos:
          sigla: "PR"
          significado: "Define que o responsável é a Parte requerente."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: RES_PFL
        classe: BIMBR.Glossário
        Fatos:
          sigla: "PFL"
          significado: "Define que o responsável é a Parte Fornecedora Líder."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: RES_GP
        classe: BIMBR.Glossário
        Fatos:
          sigla: "GP"
          significado: "Define que o responsável é o Gestor do Programa."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: RES_MA
        classe: BIMBR.Glossário
        Fatos:
          sigla: "MA"
          significado: "Define que o responsável é a Mandatária ou Agente financeiro."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: RES_AP
        classe: BIMBR.Glossário
        Fatos:
          sigla: "AP"
          significado: "Define que o responsável é do Apoio Técnico ou Gerenciadora (ver E34seção 4.1)."
          descrição: "Definição do dicionário de siglas para o Anexo IDS BIM Nacional."

    - Indivíduo:
        nome: NBR15965
        classe: Normativos
        Fatos:
          norma: "NBR 15.965"
          tema: "Normas"
          subtema: "Classificação de Projeto e Construção"
          descrição: "Norma Brasileira para a classificação de objetos da construção"

    - Indivíduo:
        nome: 0M.Parte2
        classe: NBR.Parte
        Fatos:
          é.pertencente.a: "NBR15965"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Normas"
          subtema: "Parte 2 da NBR 15.965"
          descrição: "Parte 2 - Publicada em 2012"

    - Indivíduo:
        nome: 0M
        classe: NBR.0M
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Normas"
          subtema: "Materiais"
          descrição: "Materiais - Derivado de Tabela 41 da Omniclass"

    - Indivíduo:
        nome: 0M.00
        classe: NBR.0M
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Materiais"
          descrição: "Materiais"

    - Indivíduo:
        nome: 0M.10
        classe: NBR.M.Químico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos"
          descrição: "Elementos da Tabela Periódica dos Elementos Químicos de Mendeleev"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Elementos Químicos Sólidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.01
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Carbono"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.03
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Silício"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.05
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Fósforo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.07
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Enxofre"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.09
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Cálcio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.11
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Iodo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.13
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Boro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.15
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Magnésio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.17
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Alumínio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.19
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Potássio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.21
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Titânio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.23
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Vanádio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.25
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Crômio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.27
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Manganês"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.29
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Feno"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.31
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Cobalto"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.33
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Níquel"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.35
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Cobre"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.37
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Zinco"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.39
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Arsênico"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.41
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Molibdênio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.43
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Prata"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.45
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Cádmio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.47
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Estanho"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.49
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Antimônio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.51
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Tungstênio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.53
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Ouro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.55
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Chumbo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.10.57
        classe: NBR.M.Químico.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Sólidos"
          descrição: "Bismuto"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.30
        classe: NBR.M.Químico.Líquido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Líquidos"
          descrição: "Elementos Químicos Líquidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.30.01
        classe: NBR.M.Químico.Líquido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Líquidos"
          descrição: "Mercúrio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Elementos Químicos Gasosos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.01
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Hidrogênio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.03
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Hélio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.05
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Nitrogênio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.07
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Oxigênio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.09
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Flúor"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.11
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Neônio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.13
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Cloro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.15
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Argônio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.17
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Criptônio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.19
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Xenônio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.10.40.21
        classe: NBR.M.Químico.Gasoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Elementos Químicos Gasosos"
          descrição: "Radônio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20
        classe: NBR.M.Composto.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Materiais Compostos Sólidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10
        classe: NBR.M.Composto.Sólido
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Materiais Compostos Minerais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Rochas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.01
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Granitos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.03
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Mármores"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.05
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Luminária"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.07
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Mineira"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.09
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Goiás"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.11
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Miracema"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.13
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Madeira"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.15
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Sabão"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.17
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Lagoa Santa"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.19
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos sólidos"
          descrição: "Pedra Cariri"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.50
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos de rochas"
          descrição: "Rochas a base de quartzo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.50.01
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos de rochas"
          descrição: "Quartzo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.50.03
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos de rochas"
          descrição: "Arenito"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.01.50.05
        classe: NBR.M.Composto.Rocha
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos de rochas"
          descrição: "Areia"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Argilas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.01
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Argila"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.03
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Argila refratária (queimada)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.05
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Bentonita"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.07
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Argila expandida"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.09
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Cerâmica"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.09.01
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Barro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.09.03
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Terracota"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.09.05
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Xisto refratário (queimado)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.09.07
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Porcelana"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.03.09.09
        classe: NBR.M.Argila
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Argilas"
          descrição: "Louças"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Outros materiais cimentícios"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.01
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Solos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimentos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.01
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento comum"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.01.01
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento Portland comum CP-I"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.01.02
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento Portland comum CP-l-S"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.03
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento composto CP-II"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.03.01
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento escória CP-II-E"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.03.02
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento Filler CP-lI-F"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.03.03
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento pozolânico CP-II-Z"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.05
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento alto forno CP-III"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.07
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento pozolânico CP-IV"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.09
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento de alta resistência inicial CP-V-ARI"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.03.11
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cimento branco CP-B"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.05
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cales"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.05.01
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cal"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.05.02
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cal virgem"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.05.03
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cal extinta"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.05.04
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cal hidratada"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.05.05
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Cal hidráulica"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.07
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Gesso"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.09
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Silicato de cálcio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.05.11
        classe: NBR.M.Cimentício
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Material cimentício"
          descrição: "Magnésia"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Betuminosos e minerais petroquímicos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07.01
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Asfaltos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07.01.01
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Asfalto"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07.01.02
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Asfalto modificado por polímero"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07.03
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Alcatrão de carvão"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07.03.01
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Breu de alcatrão de carvão"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.07.05
        classe: NBR.M.Betuminoso
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Betuminosos"
          descrição: "Parafinas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.09
        classe: NBR.M.Natural.Não.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral natural não metálico"
          descrição: "Outros minerais não metálicos naturais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.09.01
        classe: NBR.M.Natural.Não.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral natural não metálico"
          descrição: "Crisotila"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.09.03
        classe: NBR.M.Natural.Não.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral natural não metálico"
          descrição: "Grafite"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.09.05
        classe: NBR.M.Natural.Não.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral natural não metálico"
          descrição: "Preto de carbono"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.09.07
        classe: NBR.M.Natural.Não.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral natural não metálico"
          descrição: "Sal (cloreto de sódio)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11
        classe: NBR.M.Mineral.Artificial
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral artificial"
          descrição: "Outros minerais que não ocorrem naturalmente"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.01
        classe: NBR.M.Mineral.Artificial
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral artificial"
          descrição: "Vidros e materiais como o vidro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.01.01
        classe: NBR.M.Mineral.Artificial
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral artificial"
          descrição: "Vidro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.01.02
        classe: NBR.M.Mineral.Artificial
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Mineral artificial"
          descrição: "Porcelana esmaltada"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.03
        classe: NBR.M.Outro.Mineral
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros minerais"
          descrição: "Outros minerais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.03.01
        classe: NBR.M.Outro.Mineral
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros minerais"
          descrição: "Cinzas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.03.02
        classe: NBR.M.Outro.Mineral
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros minerais"
          descrição: "Fibra de carbono"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.03.03
        classe: NBR.M.Outro.Mineral
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros minerais"
          descrição: "Carboneto de silício"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.10.11.03.04
        classe: NBR.M.Outro.Mineral
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros minerais"
          descrição: "Cermet"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Compostos metálicos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ferro liga"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Aços carbono"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.03
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Aços inoxidáveis"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.05
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Outros aços"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.07
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Outras ligas de ferro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.07.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ferro fundido"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.07.02
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ferro forjado"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.07.03
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ferro fundido dúctil"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.01.07.04
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ferro maleável"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.03
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de alumínio"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.03.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de alumínio-zinco"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.05
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de cobre"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.05.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Latões"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.05.03
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Bronzes"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.07
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de zinco"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.07.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de zinco-chumbo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.07.01.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Zamac"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.07.03
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Outras ligas de zinco"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.07.03.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Mazac"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.09
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de chumbo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.09.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Ligas de chumbo e estanho"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.09.01.01
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Teme"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.20.11
        classe: NBR.M.Metálico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Compostos metálicos"
          descrição: "Outras ligas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Vegetação"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.01
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Materiais de vegetais em geral"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.01.01
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Celulose"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.01.03
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Papeis"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.01.05
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Têxteis"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.01.07
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Resíduos de combustão"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03
        classe: NBR.M.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Vegetais"
          descrição: "Materiais de árvores"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Madeira"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Madeiras resinosas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.01
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Pinus"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.02
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Peroba"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.03
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Mogno"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.04
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Cedro vermelho ocidental"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.05
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Angelim-pedra (Hymenolobium)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.06
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Cedro (Cedrela Odorata)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.07
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Cerejeira (Ambuana Caerensis)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.08
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Pau-marfim (Agonandra Brasiliensis)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.09
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Pequiá (Caryocar Villosum)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.01.10
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Sucupira (Bowdichia Nitida)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Madeira de lei"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.01
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Carvalho branco"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.02
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Carvalho vermelho"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.03
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Bordo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.04
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Curupixá (Micropholis Venulosa)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.05
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Goiabão (Pouteria Pachicarpa)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.06
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Ipê (Tabebuia)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.07
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Jatobá (Hymenaea Courbani)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.08
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Louro-vermelho (Nectrandra Rubra)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.09
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Marupá (Simarouba Amara)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.10
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Massaranduba (Manilkara Elata)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.11
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Muiracatira (Astmium Lecointer)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.12
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Pau-amarelo (Euxylophora Paraensis)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.13
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Cumarú (Dipteryx Odorata)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.01.03.14
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Jacarandá"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.03
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Outras partes da árvore"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.03.03.01
        classe: NBR.M.Madeira
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Madeiras"
          descrição: "Casca de árvore"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.05
        classe: NBR.M.Grama
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gramíneas"
          descrição: "Materiais de gramíneas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.05.01
        classe: NBR.M.Grama
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gramíneas"
          descrição: "Bambu"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.05.02
        classe: NBR.M.Grama
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gramíneas"
          descrição: "Grama"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.05.03
        classe: NBR.M.Grama
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gramíneas"
          descrição: "Linho"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.05.04
        classe: NBR.M.Grama
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gramíneas"
          descrição: "Vime"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.30.05.05
        classe: NBR.M.Grama
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gramíneas"
          descrição: "Palha"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.40
        classe: NBR.M.Planta
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outras plantas"
          descrição: "Material de outras plantas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.40.01
        classe: NBR.M.Planta
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outras plantas"
          descrição: "Borracha natural"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.40.03
        classe: NBR.M.Planta
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outras plantas"
          descrição: "Algodão"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.40.05
        classe: NBR.M.Planta
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outras plantas"
          descrição: "Juta"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.40.07
        classe: NBR.M.Planta
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outras plantas"
          descrição: "Cortiça"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Outros materiais orgânicos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Materiais de origem animal"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01.01
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Materiais de pelo animal"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01.01.01
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Lá"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01.01.02
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Crina"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01.03
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Outros materiais de origem animal"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01.03.01
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Couro"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.01.03.02
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Sebo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.03
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Materiais de insetos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.03.01
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Seda"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.50.03.02
        classe: NBR.M.Orgânico
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Outros materiais orgânicos"
          descrição: "Cera de abelha"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Compostos sintéticos sólidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.01
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Ácidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.03
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Bases (álcalis)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.05
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Sais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Plásticos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.01
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Acrilonitrila-butadieno-estireno (ABE)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.02
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Acrílico - polimetilmetacrilato"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.03
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Epóxi"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.04
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Poliamida"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.05
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Polibutileno (PB)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.06
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Fenólicos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.07
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Policarbonato"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.08
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Poliéster"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.09
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Polietileno (PE)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.10
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Polietileno reticulado (PE-X)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.11
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Poli-isocianurato"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.12
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Polipropileno"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.13
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Polipropileno copolímero random (PP-R)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.14
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Poliestireno"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.15
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Poliuretano"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.16
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Cloreto de polivinil (PVC)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.17
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Cloreto de polivinil - não plastificado (U-PVC)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.18
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Policloreto de vinila clorado (CPVC)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.19
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Fluoreto de polivinilideno"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.20
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Ureia formaldeído"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.07.21
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Vinil"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.09
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Borrachas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.09.01
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Borracha butílica"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.09.02
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Neoprene"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.09.03
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Silicone"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.09.04
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Polisulfato"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.11
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Outros compostos petroquímicos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.11.01
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Parafina"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.11.02
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Ceras"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.20.60.13
        classe: NBR.M.Composto.Sintético
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Composto petroquímico ou sintético"
          descrição: "Outros compostos sintéticos sólidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Líquidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água doce"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água da chuva"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01.02
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água mineral"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01.03
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água destilada"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01.04
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água deionizada"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01.05
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água dura"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.01.06
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água de reuso"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.03
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água salgadas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10.03.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Água do mar"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.20
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Soluções a base de água"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.20.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Soluções acidas a base de água"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.20.03
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Soluções básicas (alcalinas) a base de água"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.20.05
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Outras soluções a base de água"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Minerais líquidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Produtos de petróleo"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30.01.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Gasolina"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30.01.02
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Óleos diesel"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30.01.03
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Óleos combustíveis"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30.01.04
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Querosene"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.30.03
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Óleos minerais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.40
        classe: NBR.M.Líquido.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos derivados de plantas"
          descrição: "Líquidos derivados de plantas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.40.01
        classe: NBR.M.Líquido.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos derivados de plantas"
          descrição: "Óleos vegetais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.40.03
        classe: NBR.M.Líquido.Vegetal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos derivados de plantas"
          descrição: "Outros líquidos derivados de plantas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.50
        classe: NBR.M.Líquido.Animal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos de origem animal"
          descrição: "Líquidos de origem animal"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.50.01
        classe: NBR.M.Líquido.Animal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos de origem animal"
          descrição: "Óleos de peixe"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.50.03
        classe: NBR.M.Líquido.Animal
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos de origem animal"
          descrição: "Outros líquidos de origem animal"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.60
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Líquidos sintéticos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.60.01
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Álcoois"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.60.03
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Lubrificantes"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.60.05
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Amônia"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.70
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Outros líquidos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.30.10
        classe: NBR.M.Solução.Sintética
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Líquidos e soluções sintéticas"
          descrição: "Águas"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Gases"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.10
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Gases naturais"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.10.01
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Ar natural"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.10.03
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Dióxido de carbono"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.10.05
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Monóxido de carbono"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.10.07
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Vapor de água"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.20
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Gases de hidrocarbonetos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.20.01
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Propano"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.20.03
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Gás butano"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.20.05
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "GLP"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Gases refrigerantes"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Fluorocarbonos"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.01
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Triclorofluorometano (CFC-11)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.02
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Diclorodifluorometano (CFC-12)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.03
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Clorotrifluorometano (CFC-13)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.04
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Clorodifluorometano  (HCFC-22)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.05
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Trifluorometano (HFC-23)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.06
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Triclorotrifluoretano (CFC-113)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.07
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Diclorotetrafluoretano (CFC-114)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.08
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Cloropentafluoretano (CFC-115)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.09
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Hexafluoroetano (CFC-116)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.10
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Tetrafluoroetano (HFC-134a)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.30.01.11
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Heptafluoropropano (HFC-227ea)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.40
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Outros gases"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.40.01
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Halon"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.40.01.01
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Bromoclorodifluorometano (Halon 1211)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

    - Indivíduo:
        nome: 0M.40.40.01.02
        classe: NBR.M.Gás
        Fatos:
          é.pertencente.a: "0M.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Materiais"
          subtema: "Gases"
          descrição: "Bromotrifluorometano (Halon 1301)"
          categoria.revit: "[ OST_Material ]"
          material.revit: "Nome do material da biblioteca de materiais revit"
          classe.ifc: "[ IfcMaterial : IfcLabel : IfcText ]"
          material.ifc: "Nome do material da biblioteca de materiais ifc"

---
