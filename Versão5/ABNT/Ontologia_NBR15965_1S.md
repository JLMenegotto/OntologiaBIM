---
type: NBR15965_1S
título: Arquivo de consulta do tema NBR15965_1S
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 03/12/2026 10:27:49
---
```yaml

Ontologia:
  Informação:
          Autor: "Prof. José Luis Menegotto - DEG/POLI/UFRJ"
          Organização: "Escola Politécnica da UFRJ"
          DataHora: "03/12/2026 10:23:35"
          Explicação: "Formalizar a Norma brasileira NBR15965 no domínio do Sistema de classificação ABNT da construção."
          Explicación: "Formalizar la Norma brasileña NBR15965 en el dominio del Sistema de clasificación de la construcción."
          Explanation: "Formalize the Brazilian Standard NBR15965 within the domain of the Construction Classification System"

  Classes:
    - Classe: Erro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.Inespecíficos
      Definição:
        pt: "Classe que aponta um erro que não está catalogado na ontologia."
        es: "Clase que apunta a un error que no está catalogado en la ontología."
        en: "Class that points to an error that is not cataloged in the ontology."

    - Classe: Falta.Código
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de código faltante ou errado."
        es: "Clase que apunta a un error de finalización de código faltante o incorrecto."
        en: "Class that points to a missing or incorrect code completion error."

    - Classe: Falta.Data
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de falta de data."
        es: "Clase que apunta a una fecha de ausencia de error de relleno."
        en: "Class that points to a date missing fill error."

    - Classe: Falta.Nome
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de nome faltante ou errado."
        es: "Clase que apunta a un error de relleno de nombre faltante o incorrecto."
        en: "Class that points to a missing or incorrect name filling error."

    - Classe: Falta.Unidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de falta de unidade."
        es: "Clase que apunta a un error de relleno de unidades."
        en: "Class that points to a unit fill error."

    - Classe: Falta.Valor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de falta de valor."
        es: "Clase que apunta a un error de relleno de valor faltante."
        en: "Class that points to a missing value fill error."

    - Classe: Falta.Altimetria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Posicionamento
      Definição:
        pt: "Classe que aponta um erro de posicionamento geográfico em altimetria. Análises energética, solar logística etc. comprometidas."
        es: "Clase que indica un error de posicionamiento geográfico en altimetría. Análisis de energía, solar, logística, etc. comprometidos."
        en: "Class indicating a geographic positioning error in altimetry. Energy, solar, logistics, etc. analyses compromised."

    - Classe: Falta.Geolocalizar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Posicionamento
      Definição:
        pt: "Classe que aponta um erro de posicionamento geográfico. Análises energética, solar logística etc. comprometidas."
        es: "Clase que indica un error de posicionamiento geográfico. Análisis de energía, solar, logística, etc., comprometidos."
        en: "Class indicating a geographic positioning error. Energy, solar, logistics, etc. analyses compromised."

    - Classe: Falta.Orientar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Posicionamento
      Definição:
        pt: "Classe que aponta um erro de posicionamento de orientação respecto ao Norte. Análises energética, solar logística etc. comprometidas."
        es: "Clase que indica un error de posicionamiento de orientación respecto al Norte. Análisis de energía, solar, logística, etc., comprometidos."
        en: "Class indicating a orientation positioning error relative to the North. Energy, solar, logistics, etc. analyses compromised."

    - Classe: Erro.Arquitetônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Arquitetônicas."
        es: "Clase que apunta a un error de diseño relacionado con problemas arquitectónicos."
        en: "Class that points to a design error related to Architectural issues."

    - Classe: Erro.de.Acabamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Acabamentos."
        es: "Clase que apunta a un error de diseño relacionado con problemas de acabado."
        en: "Class that points to a design error related to Finishing issues."

    - Classe: Erro.de.Circulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Circulações."
        es: "Clase que apunta a un error de diseño relacionado con problemas de circulación."
        en: "Class that points to a design error related to Circulation issues."

    - Classe: Erro.de.Equipamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Equipamentos."
        es: "Clase que apunta a un error de diseño relacionado con problemas de equipo."
        en: "Class that points to a design error related to Equipment issues."

    - Classe: Erro.de.Implantação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Implantação."
        es: "Clase que apunta a un error de proyecto relacionado con problemas de despliegue."
        en: "Class that points to a project error related to Deployment issues."

    - Classe: Erro.de.Instalações
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Instalações."
        es: "Clase que apunta a un error de diseño relacionado con problemas de Instalaciones."
        en: "Class that points to a design error related to Installations issues."

    - Classe: Erro.de.Mobiliário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Mobiliário."
        es: "Clase que señala un error de diseño relacionado con problemas de muebles."
        en: "Class that points out a design error related to furniture issues."

    - Classe: Erro.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Segurança (Incêndio, Risco de queda, etc.)."
        es: "Clase que apunta a un error de diseño relacionado con problemas de seguridad (incendio, riesgo de caída, etc.)."
        en: "Class that points to a design error related to Safety issues (Fire, Risk of falling, etc.)."

    - Classe: Erro.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Estruturais."
        es: "Clase que apunta a un error de diseño relacionado con problemas estructurales."
        en: "Class that points to a design error related to structural issues."

    - Classe: Erro.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Funcionais."
        es: "Clase que apunta a un error de diseño relacionado con problemas funcionales."
        en: "Class that points to a design error related to Functional issues."

    - Classe: Erro.Legal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Legais (Prefeituras, Códigos, Normas, etc)."
        es: "Clase que señala un error de diseño relacionado con cuestiones legales (ayuntamientos, códigos, normas, etc.)."
        en: "Class that points out a design error related to Legal issues (City Halls, Codes, Standards, etc.)."

    - Classe: Erro.Paisagístico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Paisagísticas."
        es: "Clase que apunta a un error de diseño relacionado con problemas de paisaje."
        en: "Class that points to a design error related to Landscape issues."

    - Classe: Erro.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Urbanas."
        es: "Clase que señala un error de diseño relacionado con problemas urbanos."
        en: "Class that points to a design error related to Urban issues."

    - Classe: NBR.0M
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 0M - Códigos de Materiais."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 0M - Códigos de materiales."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 0M - Material Codes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "0M"

    - Classe: NBR.0P
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 0P - Códigos de Propriedades."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 0P - Códigos de propiedad."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 0P - Property Codes."
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "0P"

    - Classe: NBR.1D
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 1D - Códigos de Disciplinas."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 1D - Códigos temáticos."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 1D - Subject Codes."
      Elementos:
        classe.ifc: "[ IfcActor ]"
      Códigos:
        código.abnt: "1D"

    - Classe: NBR.1F
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 1F - Códigos de Fases."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 1F - Códigos de fase."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 1F - Phase Codes."
      Elementos:
        categoria.revit: "[ OST_Phases ]"
        classe.ifc: "[ IfcTask ]"
      Códigos:
        código.abnt: "1F"

    - Classe: NBR.1S
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 1S - Códigos de Serviços."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 1S - Códigos de servicio."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 1S - Service Codes."
      Elementos:
        classe.ifc: "[ IfcActor ]"
      Códigos:
        código.abnt: "1S"

    - Classe: NBR.2C
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 2C - Códigos de Produtos Construtivos."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 2C - Códigos de productos de construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 2C - Construction Product Codes."
      Códigos:
        código.abnt: "2C"

    - Classe: NBR.2N
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 2N - Códigos de Recursos Humanos."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 2N - Códigos de Recursos Humanos."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 2N - Human Resources Codes."
      Códigos:
        código.abnt: "2N"

    - Classe: NBR.2Q
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 2Q - Códigos de Equipamentos."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 2Q - Códigos de equipos."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 2Q - Equipment Codes."
      Códigos:
        código.abnt: "2Q"

    - Classe: NBR.3E
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 3E - Códigos de Elementos da Construção."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 3E - Códigos de Elementos de Construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 3E - Construction Element Codes."
      Códigos:
        código.abnt: "3E"

    - Classe: NBR.3R
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 3R - Códigos de Recursos da Construção."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 3R - Códigos de Recursos de Construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 3R - Construction Resource Codes."
      Códigos:
        código.abnt: "3R"

    - Classe: NBR.4A
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos. ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 4A - Códigos de Ambientes."
        es: "Códigos. ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 4A - Códigos Ambientales."
        en: "Codes. ABNT of the construction classification system in Brazil - NBR 15.965 - 4A - Environment Codes."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace : IfcRelSpaceBoundary : IfcSpaceType : IfcSpaceTypeEnum ]"
      Códigos:
        código.abnt: "4A"

    - Classe: NBR.4U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 4U - Códigos de Unidades Funcionais."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 4U - Códigos de Unidad Funcional."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 4U - Functional Unit Codes."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace : IfcRelSpaceBoundary : IfcSpaceType : IfcSpaceTypeEnum ]"
      Códigos:
        código.abnt: "4U"

    - Classe: NBR.5I
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 5I - Códigos de Informação da Construção."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 5I - Códigos de Información de la Construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 5I - Construction Information Codes."
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "5I"

    - Classe: SUS.Volume
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Caderno
        Niv4: SUS.Informação
      Definição:
        pt: "Volumes do Caderno SomaSUS. Sistema Único de Saúde no Brasil."
        es: "Volúmenes del Cuaderno SomaSUS. Sistema Unificado de Salud en Brasil."
        en: "Volumes of the SomaSUS Notebook. Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.54.12.16 ]"

    - Classe: SUS.Area
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente não totalmente enclausurado do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno que no está completamente encerrado dentro del Sistema Único de Salud en Brasil."
        en: "It refers to an environment that is not entirely enclosed within the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Box
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente fechado e pequeno, normalmente para atender pacientes do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno cerrado y pequeño, normalmente destinado a atender a pacientes del Sistema Único de Salud en Brasil."
        en: "It refers to a closed and small environment, usually to serve patients from the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Consultório
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente de tipo consultório médico do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno tipo consulta médica del Sistema Único de Salud en Brasil."
        en: "It refers to a medical office-type environment of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Enfermaria
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente equipado para cumprir funcões de enfermaria do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno equipado para desempeñar funciones de sala del Sistema Único de Salud en Brasil."
        en: "It refers to an environment equipped to perform ward functions of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Laboratório
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente equipado para cumprir funcões laboratoriais do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno equipado para desempeñar funciones de laboratorio del Sistema Unificado de Salud en Brasil."
        en: "It refers to an environment equipped to perform laboratory functions of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Piscina
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente fechado ou aberto para piscinas de tratamento médico do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno cerrado o abierto para las piscinas de tratamiento médico del Sistema Único de Salud en Brasil."
        en: "It refers to an enclosed or open environment for medical treatment pools of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Posto
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um posto de enfermagem associado a uma enfermaria do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un puesto de enfermería asociado a una sala del Sistema Único de Salud en Brasil."
        en: "It refers to a nursing post associated with a ward of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Quarto
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um quarto de internação do Sistema Único de Saúde no Brasil."
        es: "Se refiere a una sala de hospitalización del Sistema Único de Salud en Brasil."
        en: "It refers to an inpatient room of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Sala
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a uma sala para funcionar como atendimento administrativo ou técnico do Sistema Único de Saúde no Brasil."
        es: "Se refiere a una sala destinada a servir como atención administrativa o técnica para el Sistema Unificado de Salud en Brasil."
        en: "It refers to a room intended to serve as administrative or technical care for the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Zoneamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Funcional
      Definição:
        pt: "Se refere a um zoneamento hospitalar definido do Sistema Único de Saúde no Brasil."
        es: "Se refiere a una zonificación hospitalaria definida por el Sistema Unificado de Salud en Brasil."
        en: "It refers to a hospital zoning defined by the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Unidade.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Funcional
      Definição:
        pt: "São as Unidades funcionais hospitalares definidas no Sistema Único de Saúde do Brasil. "
        es: "Estas son las unidades hospitalarias funcionales definidas en el Sistema Unificado de Salud de Brasil."
        en: "These are the functional hospital units defined in the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.74 ]"

    - Classe: SUS.Setor
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Funcional
      Definição:
        pt: "São os Setores hospitalares definidos pelo Sistema Único de Saúde do Brasil."
        es: "Estos son los sectores hospitalarios definidos por el Sistema Unificado de Salud de Brasil."
        en: "These are the hospital sectors defined by the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.74 ]"

    - Classe: SUS.Robot
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Equipamentos médicos robóticos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Equipamiento médico robótico utilizado en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Robotic medical equipment used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Equipamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Equipamentos médicos convencionais usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Equipamiento médico convencional utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Conventional medical equipment used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Dispositivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Dispositivos médicos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Dispositivos médicos utilizados en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Medical devices used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Instrumento
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Instrumental médico utilizado nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Instrumentos médicos utilizados en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Medical instruments used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Mobília.de.Saúde
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Mobiliário específico com função terapéutica para pacientes dos hospitais do Sistema Único de Saúde do Brasil."
        es: "Mobiliario específico con función terapéutica para pacientes en hospitales del Sistema Único de Salud de Brasil."
        en: "Specific furniture with therapeutic function for patients in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Mobília
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Hotelaria
      Definição:
        pt: "Mobiliários comuns que não tem funcionalidade terapeútica usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Mobiliario común que no tiene funcionalidad terapéutica utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Common furniture that does not have therapeutic functionality used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Rouparia
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Hotelaria
      Definição:
        pt: "Roupa de cama usada em hospitais do Sistema Único de Saúde do Brasil."
        es: "Cama utilizada en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Bedding used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Alimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Hotelaria
      Definição:
        pt: "Elementos para alimentação usados em hospitais do Sistema Único de Saúde do Brasil."
        es: "Elementos para alimentos utilizados en hospitales del Sistema Unificado de Salud Brasileño."
        en: "Elements for food used in hospitals of the Brazilian Unified Health System."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: Continente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "Continente."
        es: "Continente."
        en: "Continent."

    - Classe: SubContinente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "SubContinente."
        es: "SubContinente."
        en: "SubContinent."

    - Classe: Bioma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "Região que define características da vida do ambiente natural."
        es: "Región que define las características de la vida en el entorno natural."
        en: "Region that defines characteristics of life in the natural environment."

    - Classe: País
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "País."
        es: "Country."
        en: "Country."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Nação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Nação"
        es: "Nación"
        en: "Nation"
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Região Geográfica do Brasil. do Brasil há 5 Regiões Geográficas principais."
        es: "Región geográfica de Brasil. de Brasil hay 5 regiones geográficas principales."
        en: "Geographical Region of Brazil. of Brazil there are 5 main Geographic Regions."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Intermediária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Região Geográfica Intermediária. Definidas pelo IBGE do Brasil há 133 Regiões Geográficas Intermediárias, de escala maior, são articuladas por capitais regionais ou grandes centros urbanos. Pensadas para organizar o território articulando as Regiões Geográficas Imediatas por meio de um polo de hierarquia superior diferenciado a partir dos fluxos de gestão privado e público e da existência de funções urbanas de maior complexidade."
        es: "Región Geográfica Intermedia. Definida por IBGE de Brasil, hay 133 Regiones Geográficas Intermedias, de mayor escala, articuladas por capitales regionales o grandes centros urbanos. Diseñadas para organizar el territorio articulando las Regiones Geográficas Inmediatas a través de un polo jerarquíco superior diferenciado basado en flujos de gestión privada y pública y en la existencia de funciones urbanas más complejas."
        en: "Intermediate Geographic Region. Defined by IBGE of Brazil, there are 133 Intermediate Geographic Regions, of larger scale, articulated by regional capitals or large urban centers. Designed to organize the territory by articulating the Immediate Geographic Regions through a differentiated higher hierarchy pole based on private and public management flows and the existence of more complex urban functions."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Imediata
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Região Geográfica Imediata. Definidas pelo IBGE do Brasil há 510 Regiões Geográficas de escala menor, são articuladas por cidades médias e pequenas. É nesses centros que a população busca o que precisa no dia a dia: comprar produtos, procurar emprego, acessar serviços de saúde e educação e resolver questões em órgãos públicos, como INSS, Ministério do Trabalho e Justiça."
        es: "Región geográfica inmediata. Definida por IBGE do Brasil, hay 510 regiones geográficas de menor escala, organizadas por ciudades medianas y pequeñas. Es en estos centros donde la población busca lo que necesita en su vida diaria: comprar productos, buscar empleo, acceder a servicios de salud y educación, y resolver problemas con organismos públicos como el INSS, el Ministerio de Trabajo y Justicia."
        en: "Immediate Geographic Region. Defined by IBGE do Brasil, there are 510 smaller-scale Geographic Regions, which are organized by medium and small cities. It is in these centers that the population seeks what they need in daily life: buying products, looking for jobs, accessing health and education services, and solving issues with public agencies such as the INSS, Ministry of Labor, and Justice."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Estado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Estado."
        es: "Estado"
        en: "Status."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: UF
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Unidade Federativa do Brasil."
        es: "Unidad Federativa de Brasil"
        en: "Federative Unit of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Província
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Província."
        es: "Provincia"
        en: "Province."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Capital de um Estado do Brasil."
        es: "Capital"
        en: "Capital of a State of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Sul
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Sul do Brasil."
        es: "Ciudad capital de un Estado situado en la región sur de Brasil."
        en: "City Capital of a State located in the South region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Sudeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Sudeste do Brasil."
        es: "Ciudad capital de un estado situado en la región sureste de Brasil."
        en: "City Capital of a State located in the Southeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Norte do Brasil."
        es: "Ciudad capital de un Estado situado en la región norte de Brasil."
        en: "City Capital of a State located in the Northern region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Nordeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Nordeste do Brasil."
        es: "Ciudad capital de un Estado situado en la región noreste de Brasil."
        en: "Capital City of a State located in the Northeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.CentroOeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Centro-Oeste do Brasil."
        es: "Ciudad capital de un Estado situado en la región centro-oeste de Brasil."
        en: "Capital City of a State located in the Central-West region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade de Brasil."
        es: "Ciudad de Brasil."
        en: "City of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Sul
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Sul do Brasil."
        es: "Ciudad situada en la región sur de Brasil."
        en: "City located in the South region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Sudeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Sudeste do Brasil."
        es: "Ciudad situada en la región sureste de Brasil."
        en: "City located in the Southeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Norte do Brasil."
        es: "Ciudad situada en la región norte de Brasil."
        en: "City located in the North region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Nordeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Nordeste do Brasil."
        es: "Ciudad situada en la región noreste de Brasil."
        en: "City located in the Northeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.CentroOeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Centro-Oeste do Brasil."
        es: "Ciudad situada en la región centro-oeste de Brasil."
        en: "City located in the Central-West region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Metrópoli
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Metrópoli."
        es: "Metrópoli"
        en: "Metropolis."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Município
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Município."
        es: "Municipio"
        en: "Municipality."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Climática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Térmicas
        Niv4: Bioclimáticas
      Definição:
        pt: "Região climática."
        es: "Region climática"
        en: "Climatic region."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.Climática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Térmicas
        Niv4: Bioclimáticas
      Definição:
        pt: "Zona climática."
        es: "Zona climática"
        en: "Climate zone."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.Climática.Local
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Térmicas
        Niv4: Ilhas.de.Calor
      Definição:
        pt: "Zona climática local (ZCL) de acordo à metodologia de Stewart e Oke para qualificar ilhas de calor em áreas urbanas."
        es: "Zona climática local (ZCL) de acuerdo a la metodologia de Stewart y Oke para calificar islas de calor em areas urbanas"
        en: "Local climate zone (ZCL) according to the Stewart and Oke methodology to qualify heat islands in urban areas."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Estaca.de.Controle
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Marcador de referência é referente de notação, localizado na faixa de domínio da rodovia, ferrovia ou outro sistema de transporte espaçados a distâncias uniformes."
        es: "Un marcador de referencia es un referente de notación, ubicado en el derecho de paso de una carretera, ferrocarril u otro sistema de transporte espaciado a distancias uniformes."
        en: "A reference marker is a notation reference, located in the right-of-way of a highway, railway, or other transportation system spaced at uniform distances."
      Elementos:
        classe.ifc: "[ IfcReferentSTATION ]"

    - Classe: Estação.de.Medição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Estação de medição."
        es: "Estación de medición."
        en: "Measurement station."
      Elementos:
        classe.ifc: "[ IfcReferentSUPERELEVATIONEVENT ]"

    - Classe: Largura.de.Pista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Tipo de evento que especifica a largura num local específico ao longo de um alinhamento de estrada."
        es: "Tipo de evento que especifica el ancho en una ubicación específica a lo largo de una alineación de carretera."
        en: "Event type that specifies the width at a specific location along a road alignment."
      Elementos:
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Marco.de.Cruzamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "É a localização de uma interseção especificada pelo nome do referente. o local de intersecção das linhas de referência de ruas da intersecção. não é precisa ou determinística. "
        es: "Es la ubicación de una intersección especificada por el nombre del referente. La ubicación de intersección de las líneas de referencia de las calles de intersección. no es precisa ni determinista."
        en: "It is the location of an intersection specified by the referent name. The intersection location of the intersection street reference lines. is not precise or deterministic."
      Elementos:
        classe.ifc: "[ IfcReferentPOSITION ]"

    - Classe: Marco.de.Fronteira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Representa onde um limite administrativo (cidade ou estado) ou de manutenção (empresas ou regionais diferentes) cruza o elemento linear (trilhos ou estradas) que está sendo medido. "
        es: "Representa donde un límite administrativo (municipal o estatal) o de mantenimiento (diferentes empresas o regional) cruza el elemento lineal (ferrocarriles o carreteras) que se está midiendo."
        en: "Represents where an administrative (city or state) or maintenance (different companies or regional) boundary crosses the linear element (rails or roads) being measured."
      Elementos:
        classe.ifc: "[ IfcReferentINTERSECTION ]"

    - Classe: Marco.de.Localização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Usado para descrever completamente uma localização referenciada linearmente, dada pelo elemento line."
        es: "Se utiliza para describir completamente una ubicación referenciada linealmente, dada por el elemento de línea."
        en: "Used to fully describe a linearly referenced location, given by the line element."
      Elementos:
        classe.ifc: "[ IfcReferentKILOPOINT ]"

    - Classe: Marco.de.Milha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ponto de referencia localizado a cada milha terrestre (1.609,3 m)."
        es: "Punto de referencia situado en cada milla terrestre (1.609,3 m)."
        en: "Reference point located at every land mile (1,609.3 m)."
      Elementos:
        classe.ifc: "[ IfcReferentREFERENCEMARKER ]"

    - Classe: Marco.Geográfico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "A referência é a localização de um ponto de referência físico visível no campo."
        es: "La referencia es la ubicación de un punto de referencia físico visible en el campo."
        en: "Reference is the location of a visible physical reference point in the field."
      Elementos:
        classe.ifc: "[ IfcReferentMILEPOINT ]"

    - Classe: Marco.Quilométrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ponto de referencia localizado a cada quilômetro (1.000 m)."
        es: "Punto de referencia ubicado cada kilómetro (1.000 m)."
        en: "Reference point located every kilometer (1,000 m)."
      Elementos:
        classe.ifc: "[ IfcReferentLANDMARK ]"

    - Classe: Marco.Referencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Define uma posição num deslocamento específico ao longo de uma curva de alinhamento."
        es: "Establece una posición en un desplazamiento específico a lo largo de una curva de alineación."
        en: "Sets a position at a specific offset along an alignment curve."
      Elementos:
        classe.ifc: "[ IfcReferentBOUNDARY ]"

    - Classe: Superelevação 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Especifica a superelevação (inclinação transversal) num local específico ao longo de um alinhamento de estrada, e o tipo de transição do local anterior. "
        es: "Especifica la elevación superior (pendiente transversal) en una ubicación específica a lo largo de una alineación de carretera y el tipo de transición desde la ubicación anterior."
        en: "Specifies the superelevation (cross slope) at a specific location along a road alignment, and the type of transition from the previous location."
      Elementos:
        classe.ifc: "[ IfcReferentWIDTHEVENT ]"

    - Classe: Geo.CRS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a posição geográfica do projeto. Usada para localizar no sistema Lat-Long-Alt (Adicionada para usar com IFC4 em diante)."
        es: "Especifica la posición geográfica del proyecto. Se utiliza para localizar en el sistema Lat-Long-Alt (Añadido para su uso con IFC4 y versiones posteriores)."
        en: "Specifies the geographic position of the project. Used to locate in the Lat-Long-Alt system (Added for use with IFC4 and later)."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Altitude
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a Altitude do projeto."
        es: "Especifica la altitud del proyecto."
        en: "Specifies the Altitude of the project."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Latitude
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a Latitude do projeto."
        es: "Especifica la latitud del proyecto."
        en: "Specifies the Latitude of the project."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Longitude
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a Longitude do projeto."
        es: "Especifica la duración del proyecto."
        en: "Specifies the project length."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Eixo.Este
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a coordenada geográfica em UTM sobre o eixo Leste (Corresponde à direção da Longitude E-W)."
        es: "Especifica la coordenada geográfica en UTM sobre el eje Este (corresponde a la dirección de la longitud Este-O)."
        en: "Specifies the geographic coordinate in UTM over the East axis (Corresponds to the direction of Longitude E-W)."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Eixo.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a coordenada geográfica em UTM sobre o eixo Norte (Corresponde à direção da Latitude N-S)."
        es: "Especifica la coordenada geográfica en UTM sobre el eje norte (corresponde a la dirección de la latitud N-S)."
        en: "Specifies the geographic coordinate in UTM over the North axis (Corresponds to the direction of N-S Latitude)."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Orientação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a orientação do projeto em relação ao Norte."
        es: "Especifica la orientación del proyecto respecto al Norte."
        en: "Specifies the orientation of the project relative to North."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Area.de.Planejamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Area de Planejamento (AP). É uma macrodivisão geográfica do município que orienta ações de planejamento urbano (desenvolvimento urbano a médio e longo prazo)."
        es: "Área de Planificación (AP). Es una macrodivisión geográfica del municipio que guía las acciones de planificación urbana (desarrollo urbano a medio y largo plazo)."
        en: "Planning Area (AP). It is a geographic macrodivision of the municipality that guides urban planning actions (urban development in the medium and long term)."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Administrativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Região Administrativa (RA). É uma subdivisão territorial intermediária (menor que uma Área de Planejamento e maior que um bairro) voltada para a gestão local e a execução de serviços públicos."
        es: "Región Administrativa (RA). Es una subdivisión territorial intermedia (más pequeña que un Área de Planificación y más grande que un barrio) centrada en la gestión local y la ejecución de servicios públicos."
        en: "Administrative Region (RA). It is an intermediate territorial subdivision (smaller than a Planning Area and larger than a neighborhood) focused on local management and the execution of public services."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Area.de.Interesse.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Área de Interesse Especial (AIE). É uma delimitação territorial específica criada por lei dentro do zoneamento da cidade para receber regras urbanísticas diferenciadas."
        es: "Zona de Interés Especial (AIE). Es una delimitación territorial específica creada por ley dentro de la zonificación de la ciudad para recibir normas diferenciadas de planificación urbana."
        en: "Special Interest Area (AIE). It is a specific territorial delimitation created by law within the city's zoning to receive differentiated urban planning rules."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Area.Restringida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Área urbana com restrições de ocupação."
        es: "Zona urbana con restricciones de ocupación."
        en: "Urban area with occupancy restrictions."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Zonas da cidade de Rio de Janeiro. O zoneamento divide as macrozonas em Zonas e Subzonas para determinar o que pode ser construído em cada terreno."
        es: "Zonas de la ciudad de Río de Janeiro. La zonificación divide las macrozonas en zonas y subzonas para determinar qué se puede construir en cada parcela."
        en: "Zones of the city of Rio de Janeiro. Zoning divides macrozones into Zones and Subzones to determine what can be built on each plot."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Bairro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Bairro da cidade."
        es: "Barrio urbano."
        en: "City neighborhood."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.de.Uso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Zona de uso do zoneamento municipal da cidade de Rio de Janeiro."
        es: "Uso de la zona de zonificación municipal de la ciudad de Río de Janeiro."
        en: "Use zone of the municipal zoning of the city of Rio de Janeiro."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Macrozona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Macrozona da cidade corresponde ao Macrozoneamento com diretrizes estratégicas de crescimento urbano."
        es: "La macrozona de la ciudad corresponde a la Macrozonación con directrices estratégicas para el crecimiento urbano."
        en: "The city's macrozone corresponds to the Macrozonation with strategic guidelines for urban growth."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcKerb ]"

    - Classe: Quadra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Quadra de um bairro. Unidade urbana delimitada por vias de acesso."
        es: "Bloque de barrio. Unidad urbana delimitada por vías de acceso."
        en: "Block of a neighborhood. Urban unit delimited by access roads."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Gleba
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Terreno amplo que ainda não foi loteado."
        es: "Grandes terrenos que aún no han sido subdivididos."
        en: "Large land that has not yet been subdivided."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Loteamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Loteamento urbano."
        es: "Subdivisión urbana."
        en: "Urban subdivision."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Parcela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Parcela urbana."
        es: "Parcela urbana."
        en: "Urban plot."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Lote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Lote urbano."
        es: "Terreno urbano."
        en: "Urban lot."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Prédio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Prédio."
        es: "Edificio."
        en: "Building."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Bloco.Edificado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Bloco predial edificado."
        es: "Bloque o ala de un edificio."
        en: "Built building block."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Edifício
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Edifício."
        es: "Edificio."
        en: "Building."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Casa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Casa."
        es: "Hogar."
        en: "Home."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: HIS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Habitação de Interesse Social."
        es: "Vivienda de interés social."
        en: "Social Interest Housing."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Galpão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Galpão."
        es: "Almacén."
        en: "Warehouse."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Edícula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Edícula."
        es: "Edificio exterior."
        en: "Outbuilding."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Unidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Unidade."
        es: "Unidad."
        en: "Unit."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Setor.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Setor."
        es: "Sector."
        en: "Sector."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Divisão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Divisão."
        es: "División."
        en: "Division."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Departamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Departamento"
        es: "Departamento"
        en: "Department"
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Ambiente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Ambiente."
        es: "Medio ambiente."
        en: "Environment."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Apartamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Apartamento"
        es: "Apartamento"
        en: "Apartment"
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Núcleo.de.Circulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Núcleo de Circulação."
        es: "Centro de Circulación."
        en: "Circulation Center."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Hospital.Federal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Nacional."
        es: "Hospital Nacional."
        en: "National Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Hospital.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Estadual."
        es: "Hospital Estatal."
        en: "State Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Hospital.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Municipal."
        es: "Hospital Municipal."
        en: "Municipal Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: UBS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "UBS Unidade Básica de Saúde. Atenção primária e preventiva de saúde ofereciada pelo SUS."
        es: "Unidad Básica de Salud UBS. Atención primaria y preventiva de salud proporcionada por SUS."
        en: "UBS Basic Health Unit. Primary and preventive health care provided by SUS."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: UPA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "UPA Unidade de Pronto Atendimento de Saúde. Urgências e emergências 24x7."
        es: "Unidad de Atención de Emergencias de UPA Health. Urgencias y emergencias 24/7."
        en: "UPA Health Emergency Care Unit. Urgencies and emergencies 24x7."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Universidade.Federal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Universidade Federal."
        es: "Universidad Federal."
        en: "Federal University."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Universidade.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Universidade Estadual."
        es: "Universidad Estatal."
        en: "State University."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Escola.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Escola Estadual."
        es: "Escuela estatal."
        en: "State School."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Escola.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Escola Municipal."
        es: "Escuela Municipal."
        en: "Municipal School."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Colégio.de.Aplicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Os colégios de aplicação são instituições de ensino vinculadas a universidades, com a missão de integrar teoria e prática na formação de alunos e professores."
        es: "Los colegios de aplicación son instituciones educativas vinculadas a universidades, cuya misión es integrar teoría y práctica en la formación de estudiantes y profesores."
        en: "Application colleges are educational institutions linked to universities, with the mission of integrating theory and practice in the training of students and teachers."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Instituiçao.de.Ensino.Militar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "As instituições de ensino militar abrangem colegios militares de educação fundamental e média como as escolas de ensino profissional das Forças Armadas."
        es: "Las instituciones educativas militares incluyen escuelas militares de primaria y secundaria, como las escuelas vocacionales de las Fuerzas Armadas."
        en: "Military educational institutions include military elementary and secondary schools such as the Armed Forces vocational schools."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Estação.Meteorológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación Meteorológica gestionada por el Instituto Nacional de Meteorología (INMET), dependiente del Ministerio de Agricultura y Ganadería."
        en: "Meteorological Station managed by the National Institute of Meteorology (INMET), dependent on the Ministry of Agriculture and Livestock."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Estação.Meteorológica.Automática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica automática gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación Meteorológica Automática gestionada por el Instituto Nacional de Meteorología (INMET), dependiente del Ministerio de Agricultura y Ganadería."
        en: "Automatic Meteorological Station managed by the National Institute of Meteorology (INMET), dependent on the Ministry of Agriculture and Livestock."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Estação.Meteorológica.Convencional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica convencional gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación Meteorológica Convencional gestionada por el Instituto Nacional de Meteorología (INMET) bajo el Ministerio de Agricultura y Ganadería."
        en: "Conventional Meteorological Station managed by the National Institute of Meteorology (INMET) under the Ministry of Agriculture and Livestock."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Area.Densa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Quantidade de habitantes por quilômetro quadrado medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Número de habitantes por kilómetro cuadrado medido por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Number of inhabitants per square kilometer measured by the Brazilian Institute of Geography and Statistics."

    - Classe: Area.Pouco.Densa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Quantidade de habitantes por quilômetro quadrado medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Número de habitantes por kilómetro cuadrado medido por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Number of inhabitants per square kilometer measured by the Brazilian Institute of Geography and Statistics."

    - Classe: IDU
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - IDU (Indice de Desenvolvimento Urbano) avalia a qualidade de vida e acesso a serviços urbanos medido pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - IDU (Índice de Desarrollo Urbano) evalúa la calidad de vida y el acceso a los servicios urbanos medidos por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE Index - IDU (Urban Development Index) assesses quality of life and access to urban services measured by the Brazilian Institute of Geography and Statistics."

    - Classe: Taxa.Urbanização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Proporção entre população urbana e rural medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Proporción entre población urbana y rural medida por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Proportion between urban and rural population measured by the Brazilian Institute of Geography and Statistics."

    - Classe: Expansão.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Medida de crescimento físico das cidades estabelecida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Medida del crecimiento físico de las ciudades establecida por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Measure of physical growth of cities established by the Brazilian Institute of Geography and Statistics."

    - Classe: Macro.Auxiliar
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Macros
        Niv4: API.Macro
      Definição:
        pt: "Classe que define uma Função Auxiliar (helper) numa aplicação codificada textualmente."
        es: "Clase que define una Función Auxiliar en una aplicación codificada en texto."
        en: "Class that defines a Helper Function in a text-coded application."

    - Classe: Macro.Global
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Macros
        Niv4: API.Macro
      Definição:
        pt: "Classe que define uma Função Global numa aplicação codificada textualmente."
        es: "Clase que define una Función Global en una aplicación codificada en texto."
        en: "Class that defines a Global Function in a text-encoded application."

    - Classe: Macro.Local
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Macros
        Niv4: API.Macro
      Definição:
        pt: "Classe que define uma Função Local numa aplicação codificada textualmente."
        es: "Clase que define una Función Local en una aplicación codificada en texto."
        en: "Class that defines a Local Function in a text-encoded application."

    - Classe: Método.de.Filtragem
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para filtrar objetos numa aplicação."
        es: "Clase que define un método utilizado para filtrar objetos en una aplicación."
        en: "Class that defines a method used to filter objects in an application."

    - Classe: Método.de.Seleção
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para selecionar objetos numa aplicação."
        es: "Clase que define un método utilizado para seleccionar objetos en una aplicación."
        en: "Class that defines a method used to select objects in an application."

    - Classe: Método.de.Modelagem
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para modelar objetos numa aplicação."
        es: "Clase que define un método utilizado para modelar objetos en una aplicación."
        en: "Class that defines a method used to model objects in an application."

    - Classe: Método.de.Geometria
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para definir a geometria dos objetos numa aplicação."
        es: "Clase que define un método utilizado para definir la geometría de objetos en una aplicación."
        en: "Class that defines a method used to define the geometry of objects in an application."

    - Classe: Função.de.Código
      Hierarquia:
        Niv1: API
        Niv2: API.Visuais
        Niv3: API.Métodos.Visuais
        Niv4: API.Método.Visual
      Definição:
        pt: "Classe que define um método visual em formato funcional."
        es: "Clase que define un método visual en formato funcional."
        en: "Class that defines a visual method in functional format."

    - Classe: Bloco.de.Código
      Hierarquia:
        Niv1: API
        Niv2: API.Visuais
        Niv3: API.Métodos.Visuais
        Niv4: API.Método.Visual
      Definição:
        pt: "Classe que define um método visual em um bloco de código."
        es: "Clase que define un método visual en un bloque de código."
        en: "Class that defines a visual method in a code block."

    - Classe: NBR.S.Transacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços transacionais"
        es: "Servicios transaccionales"
        en: "Transactional services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.10 ]"

    - Classe: NBR.S.Administrativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços administrativos"
        es: "Servicios administrativos"
        en: "Administrative services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.20 ]"

    - Classe: NBR.S.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de comunicação"
        es: "Servicios de comunicación"
        en: "Communication Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.30 ]"

    - Classe: NBR.S.Conceituação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de conceituação"
        es: "Servicios de Conceptualización"
        en: "Conceptualization Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.40 ]"

    - Classe: NBR.S.Informação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de informação"
        es: "Servicios de información"
        en: "Information services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.40.80 ]"

    - Classe: NBR.S.Organização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de organização"
        es: "Servicios de organización"
        en: "Organization Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.40.85 ]"

    - Classe: NBR.S.Projetual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de desenvolvimento de projetos"
        es: "Servicios de Desarrollo de Proyectos"
        en: "Project Development Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: NBR.S.Documental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de documental"
        es: "Servicios de Documentos"
        en: "Document Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.60 ]"

    - Classe: NBR.S.Implementação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de implementação"
        es: "Servicios de Implementación"
        en: "Implementation Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.70 ]"

    - Classe: NBR.S.Operação.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de operação predial"
        es: "Servicios de Operación de Edificios"
        en: "Building Operation Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.80 ]"

    - Classe: NBR.S.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de suporte"
        es: "Servicios de apoyo"
        en: "Support Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.90 ]"

    - Classe: NBR.S.Governo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços de governo"
        es: "Servicios gubernamentales"
        en: "Government Services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.92 ]"

    - Classe: NBR.S.Adicional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Serviços
      Definição:
        pt: "Serviços adicionais"
        es: "Servicios adicionales"
        en: "Additional services"
      Elementos:
        classe.ifc: "[ IfcProcess : IfcControl : IfcActor : IfcPerson : IfcOrganization ]"
      Códigos:
        código.abnt: "[ 1S.94 ]"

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
          descrição: "Rio de Janeiro = EPSG:31983 - SIRGAS 2000 / UTM zone 23S"
          descrição: "Sistema (CRS) oficial adotado pelo Instituto Pereira Passos - IPP, Prefeitura do Rio e IBGE. Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC)."

    - Indivíduo:
        nome: G_Rio.WGS84
        classe: Geo.CRS
        Fatos:
          descrição: "Rio de Janeiro = EPSG:4674 - WGS 84 (Coordenadas geográficas globais; padrão de GPS e GeoJSON)."
          descrição: "Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC)"

    - Indivíduo:
        nome: G_Rio.UTM
        classe: Geo.CRS
        Fatos:
          descrição: "Rio de Janeiro = EPSG:4326 - WGS 84 / Pseudo-Mercator (Usado em Google Maps, OpenStreetMap e mapas web)."
          descrição: "Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC)"

    - Indivíduo:
        nome: NBR15965
        classe: Normativos
        Fatos:
          norma: "NBR 15.965"
          tema: "Normas"
          subtema: "Classificação de Projeto e Construção"
          descrição: "Norma Brasileira para a classificação de objetos da construção"

    - Indivíduo:
        nome: 1S.Parte3
        classe: NBR.Parte
        Fatos:
          é.pertencente.a: "NBR15965"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Normas"
          subtema: "Parte 3 da NBR 15.965"
          descrição: "Parte 3 - Publicada em 2014"

    - Indivíduo:
        nome: 1S
        classe: NBR.1S
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Normas"
          subtema: "Serviços para a Construção"
          descrição: "Tema 1S - Serviços - Derivada da Tabela 32 de Omniclass"

    - Indivíduo:
        nome: 1S.10
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Serviços transacionais"

    - Indivíduo:
        nome: 1S.10.10
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Marketing"

    - Indivíduo:
        nome: 1S.10.15
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Pré-qualificação"

    - Indivíduo:
        nome: 1S.10.20
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Proposta"

    - Indivíduo:
        nome: 1S.10.25
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Solicitação"

    - Indivíduo:
        nome: 1S.10.30
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Licitação"

    - Indivíduo:
        nome: 1S.10.30.01
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Apresentação de proposta"

    - Indivíduo:
        nome: 1S.10.30.02
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Recebimento de proposta"

    - Indivíduo:
        nome: 1S.10.35
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Entrevista"

    - Indivíduo:
        nome: 1S.10.40
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Seleção"

    - Indivíduo:
        nome: 1S.10.45
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Seleção de vencedor"

    - Indivíduo:
        nome: 1S.10.50
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Contratação"

    - Indivíduo:
        nome: 1S.10.50.01
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Subcontratação"

    - Indivíduo:
        nome: 1S.10.55
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Terceirização"

    - Indivíduo:
        nome: 1S.10.60
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Leasing"

    - Indivíduo:
        nome: 1S.10.65
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Financiamento"

    - Indivíduo:
        nome: 1S.10.70
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Dotação orçamentária"

    - Indivíduo:
        nome: 1S.10.75
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Aquisições e contratações"

    - Indivíduo:
        nome: 1S.10.75.01
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Cotação"

    - Indivíduo:
        nome: 1S.10.75.02
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Compra"

    - Indivíduo:
        nome: 1S.10.75.03
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Venda"

    - Indivíduo:
        nome: 1S.10.75.04
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Devolução de mercadoria"

    - Indivíduo:
        nome: 1S.10.80
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Orçamentação"

    - Indivíduo:
        nome: 1S.10.85
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Estimativas de custos"

    - Indivíduo:
        nome: 1S.10.90
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Precificação"

    - Indivíduo:
        nome: 1S.10.90.01
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Preço máximo garantido"

    - Indivíduo:
        nome: 1S.10.90.02
        classe: NBR.S.Transacional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Transacionais"
          descrição: "Preço unitário"

    - Indivíduo:
        nome: 1S.20
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Serviços administrativos"

    - Indivíduo:
        nome: 1S.20.10
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Gestão"

    - Indivíduo:
        nome: 1S.20.10.01
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Formação de equipe"

    - Indivíduo:
        nome: 1S.20.10.02
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Tomada de decisão"

    - Indivíduo:
        nome: 1S.20.10.03
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Autorização"

    - Indivíduo:
        nome: 1S.20.10.04
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Coordenação"

    - Indivíduo:
        nome: 1S.20.10.05
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Supervisão"

    - Indivíduo:
        nome: 1S.20.20
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Programação"

    - Indivíduo:
        nome: 1S.20.20.01
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Execução acelerada"

    - Indivíduo:
        nome: 1S.20.20.02
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Expedição"

    - Indivíduo:
        nome: 1S.20.20.03
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Adiamento"

    - Indivíduo:
        nome: 1S.20.30
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Emprego"

    - Indivíduo:
        nome: 1S.20.30.01
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Alocação de atividades"

    - Indivíduo:
        nome: 1S.20.30.01.00
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Recrutamento"

    - Indivíduo:
        nome: 1S.20.30.02
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Alocação de recursos"

    - Indivíduo:
        nome: 1S.20.30.02.00
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Engenharia de instalações hidráulicas"

    - Indivíduo:
        nome: 1S.20.30.03
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Alocação de tempo"

    - Indivíduo:
        nome: 1S.20.40
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Contabilidade"

    - Indivíduo:
        nome: 1S.20.40.01
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Faturamento"

    - Indivíduo:
        nome: 1S.20.40.02
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Pagamento"

    - Indivíduo:
        nome: 1S.20.40.03
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Conclusão"

    - Indivíduo:
        nome: 1S.20.40.03.00
        classe: NBR.S.Administrativo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Administrativos"
          descrição: "Reembolso"

    - Indivíduo:
        nome: 1S.30
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Serviço de comunicação"

    - Indivíduo:
        nome: 1S.30.10
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Colaboração"

    - Indivíduo:
        nome: 1S.30.10.01
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Geração de ideias"

    - Indivíduo:
        nome: 1S.30.10.02
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Reunião"

    - Indivíduo:
        nome: 1S.30.10.03
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Rede de contatos"

    - Indivíduo:
        nome: 1S.30.10.03.01
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Rede social"

    - Indivíduo:
        nome: 1S.30.15
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Verbalização"

    - Indivíduo:
        nome: 1S.30.15.01
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Debate"

    - Indivíduo:
        nome: 1S.30.15.02
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Negociação"

    - Indivíduo:
        nome: 1S.30.15.03
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Apresentação"

    - Indivíduo:
        nome: 1S.30.15.04
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Discussão"

    - Indivíduo:
        nome: 1S.30.15.05
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Relatório"

    - Indivíduo:
        nome: 1S.30.15.06
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Comentário"

    - Indivíduo:
        nome: 1S.30.15.07
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Resposta"

    - Indivíduo:
        nome: 1S.30.20
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Apontamento"

    - Indivíduo:
        nome: 1S.30.20.01
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Anotação"

    - Indivíduo:
        nome: 1S.30.20.02
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Edição"

    - Indivíduo:
        nome: 1S.30.20.03
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Correio eletrônico"

    - Indivíduo:
        nome: 1S.30.20.04
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Correspondência"

    - Indivíduo:
        nome: 1S.30.25
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Participação"

    - Indivíduo:
        nome: 1S.30.25.01
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Comparecimento"

    - Indivíduo:
        nome: 1S.30.30
        classe: NBR.S.Comunicação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Comunicação"
          descrição: "Transmissão"

    - Indivíduo:
        nome: 1S.40
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Serviços de conceituação"

    - Indivíduo:
        nome: 1S.40.10
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Visualização"

    - Indivíduo:
        nome: 1S.40.15
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Previsão"

    - Indivíduo:
        nome: 1S.40.20
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Definição de estratégia"

    - Indivíduo:
        nome: 1S.40.20.01
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Definição de metas"

    - Indivíduo:
        nome: 1S.40.25
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Autoria"

    - Indivíduo:
        nome: 1S.40.30
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Definição"

    - Indivíduo:
        nome: 1S.40.35
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Interpretação"

    - Indivíduo:
        nome: 1S.40.40
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Assimilação"

    - Indivíduo:
        nome: 1S.40.45
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Tradução"

    - Indivíduo:
        nome: 1S.40.50
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Determinação"

    - Indivíduo:
        nome: 1S.40.55
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Formalização"

    - Indivíduo:
        nome: 1S.40.60
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Formulação"

    - Indivíduo:
        nome: 1S.40.65
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Definição de escopo"

    - Indivíduo:
        nome: 1S.40.70
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Coleta de dados"

    - Indivíduo:
        nome: 1S.40.70.01
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Estudo"

    - Indivíduo:
        nome: 1S.40.70.02
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Pesquisa"

    - Indivíduo:
        nome: 1S.40.70.03
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Busca"

    - Indivíduo:
        nome: 1S.40.70.04
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Leitura"

    - Indivíduo:
        nome: 1S.40.70.05
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Investigação"

    - Indivíduo:
        nome: 1S.40.70.06
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Identificação"

    - Indivíduo:
        nome: 1S.40.70.07
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Levantamento"

    - Indivíduo:
        nome: 1S.40.70.08
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Locação"

    - Indivíduo:
        nome: 1S.40.75
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Quantificação"

    - Indivíduo:
        nome: 1S.40.75.01
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Retratação de quantidades"

    - Indivíduo:
        nome: 1S.40.75.02
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Medição"

    - Indivíduo:
        nome: 1S.40.75.03
        classe: NBR.S.Conceituação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Conceituação"
          descrição: "Enumeração"

    - Indivíduo:
        nome: 1S.40.80
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Processamento de informação"

    - Indivíduo:
        nome: 1S.40.80.01
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Avaliação quantitativa"

    - Indivíduo:
        nome: 1S.40.80.02
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Análise"

    - Indivíduo:
        nome: 1S.40.80.03
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Resolução"

    - Indivíduo:
        nome: 1S.40.80.04
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Harmonização"

    - Indivíduo:
        nome: 1S.40.80.05
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Coordenação"

    - Indivíduo:
        nome: 1S.40.80.06
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Comparação"

    - Indivíduo:
        nome: 1S.40.80.07
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Avaliação qualitativa"

    - Indivíduo:
        nome: 1S.40.80.08
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Priorização"

    - Indivíduo:
        nome: 1S.40.80.09
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Classificação de valores"

    - Indivíduo:
        nome: 1S.40.80.10
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Comparação de valores"

    - Indivíduo:
        nome: 1S.40.80.11
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Prospecção de dados"

    - Indivíduo:
        nome: 1S.40.80.12
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Otimização"

    - Indivíduo:
        nome: 1S.40.80.13
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Refinamento"

    - Indivíduo:
        nome: 1S.40.80.14
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Desenvolvimento"

    - Indivíduo:
        nome: 1S.40.80.15
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Qualificação"

    - Indivíduo:
        nome: 1S.40.80.16
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Seleção"

    - Indivíduo:
        nome: 1S.40.80.18
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Cálculo"

    - Indivíduo:
        nome: 1S.40.80.17
        classe: NBR.S.Informação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Informação"
          descrição: "Alocação"

    - Indivíduo:
        nome: 1S.40.85
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Organização"

    - Indivíduo:
        nome: 1S.40.85.01
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Ordenação de valores"

    - Indivíduo:
        nome: 1S.40.85.02
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Classificação"

    - Indivíduo:
        nome: 1S.40.85.03
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Formatação"

    - Indivíduo:
        nome: 1S.40.85.04
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Preenchimento"

    - Indivíduo:
        nome: 1S.40.85.05
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Arquivamento"

    - Indivíduo:
        nome: 1S.40.85.06
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Recuperação"

    - Indivíduo:
        nome: 1S.40.90
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Revisão"

    - Indivíduo:
        nome: 1S.40.90.01
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Monitoramento"

    - Indivíduo:
        nome: 1S.40.90.02
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Verificação"

    - Indivíduo:
        nome: 1S.40.90.03
        classe: NBR.S.Organização
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Acompanhamento"

    - Indivíduo:
        nome: 1S.40.95
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Organização"
          descrição: "Engenharia de valor"

    - Indivíduo:
        nome: 1S.50
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Serviços de projeto"

    - Indivíduo:
        nome: 1S.50.10
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Aços carbono"

    - Indivíduo:
        nome: 1S.50.20
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Aços inoxidáveis"

    - Indivíduo:
        nome: 1S.50.20.01
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Plano diretor"

    - Indivíduo:
        nome: 1S.50.20.02
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Planejamento de espaços"

    - Indivíduo:
        nome: 1S.50.30
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Sintetização do escopo de projeto"

    - Indivíduo:
        nome: 1S.50.30.01
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Resolução de problemas"

    - Indivíduo:
        nome: 1S.50.40
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Desenvolvimento de projeto"

    - Indivíduo:
        nome: 1S.50.50
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Validação de projeto"

    - Indivíduo:
        nome: 1S.50.50.01
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Verificação de projeto"

    - Indivíduo:
        nome: 1S.50.50.02
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Confirmação de projeto"

    - Indivíduo:
        nome: 1S.50.50.03
        classe: NBR.S.Projetual
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Projetuais"
          descrição: "Esclarecimento de projeto"

    - Indivíduo:
        nome: 1S.60
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Serviços de documentação"

    - Indivíduo:
        nome: 1S.60.10
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Modelagem"

    - Indivíduo:
        nome: 1S.60.10.01
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Inclusão de informação de projeto"

    - Indivíduo:
        nome: 1S.60.10.02
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Criação de conteúdo BIM"

    - Indivíduo:
        nome: 1S.60.10.03
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Montagem de conteúdo BIM"

    - Indivíduo:
        nome: 1S.60.10.04
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Anotação de conteúdo BIM"

    - Indivíduo:
        nome: 1S.60.10.05
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Criação de vistas BIM"

    - Indivíduo:
        nome: 1S.60.10.06
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Definição de folhas BIM"

    - Indivíduo:
        nome: 1S.60.10.07
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Criação de tabelas BIM"

    - Indivíduo:
        nome: 1S.60.10.08
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Ligação de arquivos BIM/CAD"

    - Indivíduo:
        nome: 1S.60.20
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Anotação"

    - Indivíduo:
        nome: 1S.60.20.01
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Atribuição"

    - Indivíduo:
        nome: 1S.60.30
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Delineação"

    - Indivíduo:
        nome: 1S.60.30.01
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Ilustração eletrônica"

    - Indivíduo:
        nome: 1S.60.30.02
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Ilustração"

    - Indivíduo:
        nome: 1S.60.30.03
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Desenho"

    - Indivíduo:
        nome: 1S.60.30.04
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Elevação"

    - Indivíduo:
        nome: 1S.60.30.05
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Diagramação"

    - Indivíduo:
        nome: 1S.60.30.06
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Rascunho"

    - Indivíduo:
        nome: 1S.60.30.07
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Desenho"

    - Indivíduo:
        nome: 1S.60.30.08
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Detalhamento"

    - Indivíduo:
        nome: 1S.60.40
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Especificação"

    - Indivíduo:
        nome: 1S.60.50
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Gravação"

    - Indivíduo:
        nome: 1S.60.50.01
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Fotografia"

    - Indivíduo:
        nome: 1S.60.50.02
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Filmagem"

    - Indivíduo:
        nome: 1S.60.60
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Armazenamento de gravações"

    - Indivíduo:
        nome: 1S.60.70
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Preparação"

    - Indivíduo:
        nome: 1S.60.80
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Indexação"

    - Indivíduo:
        nome: 1S.60.80.01
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Listagem"

    - Indivíduo:
        nome: 1S.60.90
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Atualização"

    - Indivíduo:
        nome: 1S.60.90.01
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Revisão"

    - Indivíduo:
        nome: 1S.60.90.02
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Correção"

    - Indivíduo:
        nome: 1S.60.90.03
        classe: NBR.S.Documental
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Documentação"
          descrição: "Suplementação"

    - Indivíduo:
        nome: 1S.70
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Serviços de implementação"

    - Indivíduo:
        nome: 1S.70.10
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Execução"

    - Indivíduo:
        nome: 1S.70.15
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Prototipagem"

    - Indivíduo:
        nome: 1S.70.15.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Prototipagem rápida"

    - Indivíduo:
        nome: 1S.70.20
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Fornecimento"

    - Indivíduo:
        nome: 1S.70.20.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Abastecimento"

    - Indivíduo:
        nome: 1S.70.20.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Refino"

    - Indivíduo:
        nome: 1S.70.20.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Manufatura"

    - Indivíduo:
        nome: 1S.70.20.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Fabricação"

    - Indivíduo:
        nome: 1S.70.20.04.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Pre-fabricação"

    - Indivíduo:
        nome: 1S.70.20.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Definição de componentes"

    - Indivíduo:
        nome: 1S.70.25
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Distribuição"

    - Indivíduo:
        nome: 1S.70.25.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Transporte"

    - Indivíduo:
        nome: 1S.70.25.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Frete"

    - Indivíduo:
        nome: 1S.70.25.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Manuseio"

    - Indivíduo:
        nome: 1S.70.25.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Entrega"

    - Indivíduo:
        nome: 1S.70.25.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Armazenamento"

    - Indivíduo:
        nome: 1S.70.25.06
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Estrutura temporária"

    - Indivíduo:
        nome: 1S.70.25.07
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Inventário"

    - Indivíduo:
        nome: 1S.70.30
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Pré-construção"

    - Indivíduo:
        nome: 1S.70.30.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Levantamento"

    - Indivíduo:
        nome: 1S.70.30.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Mapeamento"

    - Indivíduo:
        nome: 1S.70.30.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Medição em campo"

    - Indivíduo:
        nome: 1S.70.30.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Digitalização"

    - Indivíduo:
        nome: 1S.70.30.04.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Digitalização de edificação/instalação"

    - Indivíduo:
        nome: 1S.70.30.04.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Digitalização de documento"

    - Indivíduo:
        nome: 1S.70.30.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Análise"

    - Indivíduo:
        nome: 1S.70.30.06
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Preparação"

    - Indivíduo:
        nome: 1S.70.35
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Construção"

    - Indivíduo:
        nome: 1S.70.35.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Edificação"

    - Indivíduo:
        nome: 1S.70.35.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Forma"

    - Indivíduo:
        nome: 1S.70.35.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Concretagem"

    - Indivíduo:
        nome: 1S.70.35.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Montagem"

    - Indivíduo:
        nome: 1S.70.35.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Ligação"

    - Indivíduo:
        nome: 1S.70.35.06
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Fixação"

    - Indivíduo:
        nome: 1S.70.35.06.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Fixação com pregos"

    - Indivíduo:
        nome: 1S.70.35.06.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Aparafusamento"

    - Indivíduo:
        nome: 1S.70.35.07
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Colagem"

    - Indivíduo:
        nome: 1S.70.35.08
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Colocação"

    - Indivíduo:
        nome: 1S.70.35.09
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Içamento"

    - Indivíduo:
        nome: 1S.70.35.10
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Instalação"

    - Indivíduo:
        nome: 1S.70.35.11
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Ereção/elevação"

    - Indivíduo:
        nome: 1S.70.35.12
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Enchimento"

    - Indivíduo:
        nome: 1S.70.35.13
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Preenchimento"

    - Indivíduo:
        nome: 1S.70.35.14
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Acabamento"

    - Indivíduo:
        nome: 1S.70.40
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Pós-construção"

    - Indivíduo:
        nome: 1S.70.40.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Limpeza"

    - Indivíduo:
        nome: 1S.70.40.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Proteção"

    - Indivíduo:
        nome: 1S.70.40.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Comissionamento"

    - Indivíduo:
        nome: 1S.70.40.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Ativação"

    - Indivíduo:
        nome: 1S.70.40.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Fechamento"

    - Indivíduo:
        nome: 1S.70.45
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Confirmação de qualidade"

    - Indivíduo:
        nome: 1S.70.45.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Observação"

    - Indivíduo:
        nome: 1S.70.45.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Inspeção"

    - Indivíduo:
        nome: 1S.70.45.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Certificação"

    - Indivíduo:
        nome: 1S.70.45.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Ensaio"

    - Indivíduo:
        nome: 1S.70.45.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Amostragem"

    - Indivíduo:
        nome: 1S.70.45.06
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Garantia"

    - Indivíduo:
        nome: 1S.70.45.07
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Garantia de desempenho"

    - Indivíduo:
        nome: 1S.70.45.07.00
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Monitoramento"

    - Indivíduo:
        nome: 1S.70.50
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Desconstruçâo"

    - Indivíduo:
        nome: 1S.70.50.01
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Desmontagem"

    - Indivíduo:
        nome: 1S.70.50.02
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Demolição"

    - Indivíduo:
        nome: 1S.70.50.03
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Escavação"

    - Indivíduo:
        nome: 1S.70.50.04
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Corte"

    - Indivíduo:
        nome: 1S.70.50.05
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Disposição"

    - Indivíduo:
        nome: 1S.70.50.06
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Recuperação"

    - Indivíduo:
        nome: 1S.70.50.07
        classe: NBR.S.Implementação
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Implementação"
          descrição: "Reciclagem"

    - Indivíduo:
        nome: 1S.80
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Serviços de utilização"

    - Indivíduo:
        nome: 1S.80.10
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Seguro"

    - Indivíduo:
        nome: 1S.80.10.01
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Caução"

    - Indivíduo:
        nome: 1S.80.15
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Operação"

    - Indivíduo:
        nome: 1S.80.20
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Manutenção"

    - Indivíduo:
        nome: 1S.80.25
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Serviços"

    - Indivíduo:
        nome: 1S.80.30
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Reparos"

    - Indivíduo:
        nome: 1S.80.35
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Conservação"

    - Indivíduo:
        nome: 1S.80.40
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Melhoria"

    - Indivíduo:
        nome: 1S.80.40.01
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Renovação"

    - Indivíduo:
        nome: 1S.80.40.02
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Remodelagem"

    - Indivíduo:
        nome: 1S.80.45
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Customização"

    - Indivíduo:
        nome: 1S.80.50
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Mudança de uso"

    - Indivíduo:
        nome: 1S.80.50.01
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Conversão"

    - Indivíduo:
        nome: 1S.80.55
        classe: NBR.S.Operação.Predial
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Operação predial"
          descrição: "Mudança"

    - Indivíduo:
        nome: 1S.90
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Serviços de suporte"

    - Indivíduo:
        nome: 1S.90.10
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Assessoramento"

    - Indivíduo:
        nome: 1S.90.10.01
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Recomendação"

    - Indivíduo:
        nome: 1S.90.15
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Representação"

    - Indivíduo:
        nome: 1S.90.20
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Aconselhamento"

    - Indivíduo:
        nome: 1S.90.25
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Testemunha"

    - Indivíduo:
        nome: 1S.90.25.01
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Depoimento de especialista em testemunha"

    - Indivíduo:
        nome: 1S.90.30
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Resolução"

    - Indivíduo:
        nome: 1S.90.30.01
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Mediação"

    - Indivíduo:
        nome: 1S.90.30.02
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Arbitramento"

    - Indivíduo:
        nome: 1S.90.30.03
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Litigação"

    - Indivíduo:
        nome: 1S.90.35
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Avaliação imobiliária"

    - Indivíduo:
        nome: 1S.90.40
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Exame/análise"

    - Indivíduo:
        nome: 1S.90.45
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Consultoria"

    - Indivíduo:
        nome: 1S.90.45.01
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Engenharia"

    - Indivíduo:
        nome: 1S.90.50
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Publicidade"

    - Indivíduo:
        nome: 1S.90.55
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Relações públicas"

    - Indivíduo:
        nome: 1S.90.60
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Reprodução de documentos"

    - Indivíduo:
        nome: 1S.90.60.01
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Impressão"

    - Indivíduo:
        nome: 1S.90.60.02
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Plotagem"

    - Indivíduo:
        nome: 1S.90.65
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Submissão/solicitação de aprovação"

    - Indivíduo:
        nome: 1S.90.70
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Suporte"

    - Indivíduo:
        nome: 1S.90.70.01
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Serviços relacionados ao inquilino"

    - Indivíduo:
        nome: 1S.90.75
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Viagen"

    - Indivíduo:
        nome: 1S.90.80
        classe: NBR.S.Suporte
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Suporte"
          descrição: "Voluntariado"

    - Indivíduo:
        nome: 1S.92
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Serviços do governo"

    - Indivíduo:
        nome: 1S.92.10
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Licenciamento"

    - Indivíduo:
        nome: 1S.92.10.01
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Acreditação"

    - Indivíduo:
        nome: 1S.92.10.02
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Certificação"

    - Indivíduo:
        nome: 1S.92.20
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Revisão de plano"

    - Indivíduo:
        nome: 1S.92.30
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Permissão"

    - Indivíduo:
        nome: 1S.92.40
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Regulamento"

    - Indivíduo:
        nome: 1S.92.50
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Obrigação"

    - Indivíduo:
        nome: 1S.92.60
        classe: NBR.S.Governo
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Governo"
          descrição: "Inspeção"

    - Indivíduo:
        nome: 1S.94
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Serviços adicionais"

    - Indivíduo:
        nome: 1S.94.10
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Escritório geral"

    - Indivíduo:
        nome: 1S.94.20
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Férias"

    - Indivíduo:
        nome: 1S.94.30
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Licença médica"

    - Indivíduo:
        nome: 1S.94.40
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Feriado"

    - Indivíduo:
        nome: 1S.94.50
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Dever cívico"

    - Indivíduo:
        nome: 1S.94.60
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Desenvolvimento profissional"

    - Indivíduo:
        nome: 1S.94.60.01
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Treinamento"

    - Indivíduo:
        nome: 1S.94.60.02
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Educação"

    - Indivíduo:
        nome: 1S.94.60.03
        classe: NBR.S.Adicional
        Fatos:
          é.pertencente.a: "1S.Parte3"
          norma: "NBR 15.965"
          parte: "Parte 3"
          tema: "Serviços"
          subtema: "Adicionais"
          descrição: "Orientação"

---
