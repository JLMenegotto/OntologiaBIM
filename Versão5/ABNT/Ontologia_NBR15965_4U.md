---
type: NBR15965_4U
título: Arquivo de consulta do tema NBR15965_4U
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:22:09
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:59:13"
          Projeto-Cidade: "Rio de Janeiro"
          Projeto-Endereço: "Athos da Silveira Ramos 149"
          Projeto-Prédio: "Centro de Tecnologia"
          Projeto-Tipo: "Universidade"
          Projeto-Organização: "Escola Politécnica da UFRJ"
          Autor: "Prof. José Luis Menegotto - DEG/POLI/UFRJ"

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

    - Classe: Raiz.IDS
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Raizes
      Definição:
        pt: "Declara a Raiz do arquivo IDS."
        es: "Declara la raíz del archivo IDS."
        en: "Declare the Root of the IDS file."

    - Classe: Meta.Título
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para titular o IDS."
        es: "Declara un metadato para titular el IDS."
        en: "Declare a metadata to title the IDS."

    - Classe: Meta.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para versionar o IDS."
        es: "Declara un metadato para versionar el IDS."
        en: "Declare a metadata to version the IDS."

    - Classe: Meta.Autor
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar o autor do IDS."
        es: "Declara un metadato para identificar al autor del IDS."
        en: "Declare a metadata to identify the author of the IDS."

    - Classe: Meta.Data
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar a data de criação do IDS."
        es: "Declara un metadato para identificar la fecha de creación del IDS."
        en: "Declare a metadata to identify the date of creation of the IDS."

    - Classe: Meta.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para descrever o conteúdo do IDS."
        es: "Declara metadatos para describir el contenido del IDS."
        en: "Declare metadata to describe the contents of the IDS."

    - Classe: Especificações
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura da seção principal com todas as especificações."
        es: "Declara la apertura de la sección principal con todas las especificaciones."
        en: "Declare the opening of the main section with all the specifications."

    - Classe: Específica
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura de uma seção de especificação individualizada. "
        es: "Declara la apertura de una sección de especificaciones individualizada."
        en: "Declare the opening of an individualized specification section."

    - Classe: Específico.Ifc.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Id
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a identificação individual do objeto específico."
        es: "Declara la identificación individual del objeto específico."
        en: "Declare the individual identification of the specific object."

    - Classe: Específico.Máximo
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de máximo do requisito."
        es: "Declara un valor máximo del requisito."
        en: "Declare a maximum value of the requirement."

    - Classe: Específico.Mínimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de mínimo aceitável do requisito."
        es: "Declara un valor mínimo aceptable del requisito."
        en: "Declare a minimum acceptable value of the requirement."

    - Classe: IDS.Faceta.Atributo
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por atributos nativos do IFC (ex.: Name, Description, Tag)."
        es: "Declara una faceta de filtrado por atributos nativos del IFC (por ejemplo, Nombre, Descripción, Etiqueta)."
        en: "Declare a filtering facet by native IFC attributes (e.g., Name, Description, Tag)."

    - Classe: IDS.Faceta.Classificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por código de classificação atribuído (ex.: UniClass, OmniClass)."
        es: "Declara una faceta de filtrado mediante código de ordenación asignado (por ejemplo, UniClass, OmniClass)."
        en: "Declare a filtering facet by assigned sort code (e.g., UniClass, OmniClass)."

    - Classe: IDS.Faceta.Entidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por classe IFC e tipo predefinido (ex.: IfcWall, IfcDoor, IfcPipeSegment)."
        es: "Declara una faceta de filtrado por clase IFC y tipo predeterminado (por ejemplo, IfcWall, IfcDoor, IfcPipeSegment)."
        en: "Declare a filtering facet by IFC class and default type (e.g., IfcWall, IfcDoor, IfcPipeSegment)."

    - Classe: IDS.Faceta.Material
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos associados a um determinado material."
        es: "Declara una faceta de filtro por elementos asociados a un material particular."
        en: "Declare a filter facet by elements associated with a particular material."

    - Classe: IDS.Faceta.Parte.de
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos agregados ou localização (ex.: elementos contidos num determinado piso IfcBuildingStorey)."
        es: "Declara una faceta de filtrado por elementos agregados o ubicación (por ejemplo, elementos contenidos en un piso IfcBuildingStorey dado)."
        en: "Declare a filtering facet by aggregated elements or location (e.g., elements contained in a given IfcBuildingStorey floor)."

    - Classe: IDS.Faceta.Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos que possuam uma propriedade ou valor específico."
        es: "Declara una faceta de filtrado por elementos que tienen una propiedad o valor específico."
        en: "Declare a filtering facet by elements that have a specific property or value."

    - Classe: IDS.Necessário
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara a necessidade do requisito (obrigatório, opcional ou proibido)."
        es: "Declara la necesidad del requisito (obligatorio, opcional o prohibido)."
        en: "Declare the need for the requirement (mandatory, optional, or prohibited)."

    - Classe: IDS.Válido
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara o requisito que pode ser válidado."
        es: "Declara el requisito que puede ser validado como correcto."
        en: "Declare the requirement that can be validated as correct."

    - Classe: IDS.Propriedade.Set
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara o conjunto Pset ao qual a propriedades pertence."
        es: "Declara el conjunto Pset al que pertenece la propiedad."
        en: "Declare the Pset set to which the property belongs."

    - Classe: IDS.Propriedade.Dado
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara tipo de dado da propriedade (Inteiro, Booleano, Real, Ângulo, etc)."
        es: "Declara el tipo de dato de la propiedad (Entero, Booleano, Real, Ángulo, etc.)."
        en: "Declare the property's data type (Integer, Boolean, Real, Angle, etc)."

    - Classe: IDS.Propriedade.Valor
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara o valor concreto da propriedade."
        es: "Declara el valor concreto de la propiedad."
        en: "Declare the concrete value of the property."

    - Classe: Pset
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto de propriedades Pset de IFC."
        es: "Declara un conjunto de propiedades IFC Pset."
        en: "Declare a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declare a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declare an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declare the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declare the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declare the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declare the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declare the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declare a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declare a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declare a modifiable or dynamic value with Regex"

    - Classe: Valor.Padronizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara a estrutura de um valor padronizado com Regex."
        es: "Declara la estructura de un valor padronizado con Regex."
        en: "Declare the structure of a registered security with Regex."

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

    - Classe: Requisito.Dimensão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Formais
        Niv4: Requisito.Dimensional
      Definição:
        pt: "Declara especificações dimensionais dos elementos."
        es: "Declara especificaciones dimensionales de los elementos."
        en: "Declare dimensional specifications of the elements."

    - Classe: Requisito.Sítio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações de Situação."
        es: "Declara las especificaciones del sitio."
        en: "Declare Site Specifications."

    - Classe: Requisito.Construtivo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações gerais construtivos do Edifício"
        es: "Declara las especificaciones constructivas."
        en: "Declare Building Specifications"

    - Classe: Requisito.Andar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações gerais para o Andar."
        es: "Declara las especificaciones del suelo."
        en: "Declare Floor specifications."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Requisito.Bloco
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações de Bloco."
        es: "Declara las especificaciones del bloque."
        en: "Declare Block specifications."

    - Classe: Requisito.Ambiente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Espacial
      Definição:
        pt: "Declara especificações de Ambiente."
        es: "Declara las especificaciones de los espacios."
        en: "Declare Environment specifications."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Requisito.Zona
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Espacial
      Definição:
        pt: "Declara especificações de Zona."
        es: "Declara las especificaciones de la zona."
        en: "Declare Zone specifications."
      Elementos:
        categoria.revit: "[ OST_MEPZone ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Requisito.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Alvenarias
      Definição:
        pt: "Declara especificações de Paredes."
        es: "Declara las especificaciones de los muros."
        en: "Declare the specifications of the walls."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Requisito.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Esquadrias
      Definição:
        pt: "Declara especificações de Portas."
        es: "Declara las especificaciones de las puertas."
        en: "Declare the specifications of the doors."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Requisito.Janela
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Esquadrias
      Definição:
        pt: "Declara especificações de Janelas."
        es: "Declara las especificaciones de las ventanas."
        en: "Declare the specifications of the windows."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Requisito.Material
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Materiais
      Definição:
        pt: "Declara especificações de Materiais."
        es: "Declara las especificaciones de materiales."
        en: "Declare material specifications."
      Elementos:
        categoria.revit: "[ OST_Materials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Requisito.Térmica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Térmicos
      Definição:
        pt: "Declara especificações relativas a eficiência térmica."
        es: "Declara especificaciones de eficiencia térmica."
        en: "Declare specifications for thermal efficiency."

    - Classe: Requisito.Acústica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Acústicos
      Definição:
        pt: "Declara especificações relativas a eficiência acústica."
        es: "Declara especificaciones relacionadas con la eficiencia acústica."
        en: "Declare specifications relating to acoustic efficiency."

    - Classe: Requisito.Resistência
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Estruturais
      Definição:
        pt: "Declara especificações estruturais dos elementos."
        es: "Declara las especificaciones estructurales de los elementos."
        en: "Declare structural specifications of the elements."

    - Classe: Requisito.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Segurança
      Definição:
        pt: "Declara especificações de combate a incêndio para atender ao Corpo de Bombeiros."
        es: "Declara especificaciones de extinción de incendios para satisfacer las necesidades del Departamento de Bomberos."
        en: "Declare fire-fighting specifications to meet the needs of the Fire Department."

    - Classe: Requisito.Opcional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Optativos
        Niv4: Requisito.Optativo
      Definição:
        pt: "Declara especificações de elementos opcionais do projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        es: "Declara especificaciones de elementos opcionales del proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        en: "Declare specifications for optional elements used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"

    - Classe: Evitar.Material
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Proibidos
        Niv4: Requisito.Proibido
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: Evitar.Uso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Proibidos
        Niv4: Requisito.Proibido
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: BR.Anexo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Anexo catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Anexo catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Annex cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Aplicar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma condição de aplicabilidade do requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es una condición para la aplicabilidad del requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a condition for the applicability of the requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BR.Ativo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara se o elemento é um Ativo ou Não pela Estratégia Nacional BIM BR."
        es: "Declara si el elemento es un Activo o no según la Estrategia Nacional BIM BR."
        en: "Declare whether the element is an Asset or Not by the National BIM BR Strategy."

    - Classe: BR.Código
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um código catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un código catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a code cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Edital
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Edital catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Aviso catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Notice cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Fase
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma Fase catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una fase catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Phase cataloged in the definition of the National BIM BR Strategy."
      Códigos:
        código.abnt: "[ 1F ]"

    - Classe: BR.Glossário
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma Sigla ou abreviação catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un acrónimo o abreviatura catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an acronym or abbreviation cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Grupo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Grupo catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Grupo clasificado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Group classified in the definition of the National BIM BR Strategy."

    - Classe: BR.ID
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um ID catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un ID catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an ID cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Modificador
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Modificador catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un modificador catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Modifier cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Nacional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Catálogo de requisitos da Estratégia Nacional BIM BR."
        es: "Declara que es un Catálogo de requisitos da Estrategia Nacional BIM BR."
        en: "Declare that it is a requirement cataloged of the National BIM BR Strategy."

    - Classe: BR.Objeto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Objeto catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Objeto catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Object cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Parâmetro.Atribuído
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Item catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Artículo catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Item cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Propriedade
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Detalhe catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un detalle catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Detail cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Regime
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Regime catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un régimen catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Regime cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Requer
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BR.Transição
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma Transição catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una transición catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Transition cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Tratamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Tratamento catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un tratamiento catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Treatment cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Uso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Uso de BIM catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Uso BIM catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a BIM Use cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Predial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Predial catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Edificio catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Building Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Espacial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Espacial Funcional catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Espacial Funcional catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Functional Spatial Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Terreno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação do Terreno catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito deTerreno catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Site Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Geo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Georreferenciamento (GIS) catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Georreferenciación (GIS) catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a GIS Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Projetual
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Projeto catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Proyecto catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Project Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Luminitécnica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Luminotécnica catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Luminitechnics Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Incêndio catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Incendio catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Fire Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Prot.Atmosférica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Proteção Atmosférica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Protección Atmosférica catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is an Atmospheric Protection Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Arquitetura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Arquitetura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Arquitectura catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is an Architecture Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Estrutura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Estrutura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Estructura catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Structure Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Instalação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Instalação catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito relacionado a Instalación catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is an Installation Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.A.Acabamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo aos Acabamentos."
        es: "Declara que es un requisito relacionado con las terminaciones."
        en: "Declare that it is a Requirement related to Finishes."

    - Classe: BR.A.Acabamento.de.Piso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo aos Acabamentos de Pisos."
        es: "Declara que es un requisito relacionado con las terminaciones de los pisos."
        en: "Declare that it is a Requirement related to Floor Finishes."

    - Classe: BR.A.Ambiente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Ambientes e Programa de Necessidades."
        es: "Declara que es un requisito relacionado con las salas y locales del Programa de Necesidades."
        en: "Declare that it is a Requirement related to Environments and Program of Needs."

    - Classe: BR.A.Cobertura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Coberturas e Telhados."
        es: "Declara que es un requisito relacionado con tejados."
        en: "Declare that it is a Requirement related to Roofs and Roofs."

    - Classe: BR.A.Prédio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo à Edificação."
        es: "Declara que es un requisito de construcción."
        en: "Declare that it is a Building Requirement."

    - Classe: BR.A.Prédio.Pavimento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo aos Pavimentos da Edificação."
        es: "Declara que es un requisito relacionado con los pisos del edificio."
        en: "Declare that it is a Requirement related to the Building's Floors."

    - Classe: BR.A.Escada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Escadas."
        es: "Declara que es un requisito de escaleras."
        en: "Declare that it is a Ladder Requirement."

    - Classe: BR.A.Forro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Forros."
        es: "Declara que es un requisito relacionado con los forros."
        en: "Declare that it is a Requirement related to Linings."

    - Classe: BR.A.Guarda.Corpo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Guarda Corpos."
        es: "Declara que es un requisito de varandas y pasamanos."
        en: "Declare that it is a Bodyguard Requirement."

    - Classe: BR.A.Janela
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Janelas."
        es: "Declara que es un requisito relacionado con ventanas."
        en: "Declare that it is a Window-related Requirement."

    - Classe: BR.A.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Paredes."
        es: "Declara que es un requisito de paredes."
        en: "Declare that it is a Paredes Requirement."

    - Classe: BR.A.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Portas."
        es: "Declara que es un requisito de puertas."
        en: "Declare that it is a Port Requirement."

    - Classe: BR.A.Projeto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo ao Projeto."
        es: "Declara que es un requisito relacionado con el proyecto."
        en: "Declare that it is a Requirement related to the Project."

    - Classe: BR.A.Rampa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Rampas."
        es: "Declara que es un requisito de rampa."
        en: "Declare that it is a Ramp Requirement."

    - Classe: BR.A.Terreno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo ao Terreno."
        es: "Declara que es un requisito del terreno."
        en: "Declare that it is a Land Requirement."

    - Classe: BR.A.GIS
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo ao Georreferenciamento do Terreno."
        es: "Declara que es un requisito de GIS del terreno."
        en: "Declare that it is a GIS Land Requirement."

    - Classe: BR.E.Armadura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Armadura."
        es: "Declara que es un requisito de armadura."
        en: "Declare that it is an Armor Requirement."

    - Classe: BR.E.Estaca
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Estacas."
        es: "Declara que es un requisito relacionado con estacas estructurales."
        en: "Declare that it is a Requirement related to the Stake Structure."

    - Classe: BR.E.Fundação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Fundação Direta."
        es: "Declara que es un requisito relacionado con fundaciones directas estructurales."
        en: "Declare that it is a Requirement related to the Direct Foundation Structure."

    - Classe: BR.E.Laje
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Lajes."
        es: "Declara que es un requisito relacionado con losas estructurales."
        en: "Declare that it is a Requirement related to Lajes."

    - Classe: BR.E.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Paredes."
        es: "Declara que es un requisito relacionado con muros estructurales."
        en: "Declare that it is a Requirement related to Wall Structure."

    - Classe: BR.E.Pilar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Pilares."
        es: "Declara que es un requisito relacionado con pilares estructurales."
        en: "Declare that it is a Requirement related to the Pillar Structure."

    - Classe: BR.E.Viga
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Vigas."
        es: "Declara que es un requisito relacionado con vigas estructurales."
        en: "Declare that it is a Requirement related to Beams."

    - Classe: BR.I.Avac.Duto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Dutos de AVAC."
        es: "Declara que es un requisito relacionado con conductos HVAC."
        en: "Declare that it is a Requirement related to HVAC Ducts."

    - Classe: BR.I.Avac.Equipamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Equipamentos de AVAC."
        es: "Declara que es un requisito de equipo HVAC."
        en: "Declare that it is a HVAC Equipment Requirement."

    - Classe: BR.I.Avac.Terminal
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Terminais de AVAC como difusores ou grelhas."
        es: "Declara que es un requisito relacionado con terminales HVAC como difusores o rejillas."
        en: "Declare that it is a Requirement related to HVAC terminals such as diffusers or grilles."

    - Classe: BR.I.Elétrica.Circuito
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Circuitos de Elétrica."
        es: "Declara que es un requisito relacionado con los circuitos eléctricos."
        en: "Declare that it is a Requirement related to Electrical Circuits."

    - Classe: BR.I.Elétrica.Disjuntor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Disjuntores de Elétrica."
        es: "Declara que es un requisito relacionado con los interruptores eléctricos."
        en: "Declare that it is a Requirement related to Electrical Circuit Breakers."

    - Classe: BR.I.Elétrica.Eletroduto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Eletrodutos de Elétrica."
        es: "Declara que es un requisito relacionado con las tuberías de energía eléctrica."
        en: "Declare that it is a Requirement related to Electric Power Pipelines."

    - Classe: BR.I.Elétrica.Interruptor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Interruptores de Elétrica."
        es: "Declara que es un requisito relacionado con los interruptores eléctricos."
        en: "Declare that it is a Requirement related to Electrical Switches."

    - Classe: BR.I.Elétrica.Quadro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Quadros de distribuição Elétrica."
        es: "Declara que es un requisito relacionado con los cuadros de distribución eléctrica."
        en: "Declare that it is a Requirement related to Electrical Distribution Panels."

    - Classe: BR.I.Elétrica.SPDA
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a SPDA para proteção de Elétrica contra descargas atmosféricas."
        es: "Declara que es un requisito relacionado con la SPDA para la protección de eléctrica contra descargas atmosféricas."
        en: "Declare that it is a requirement related to the SPDA for the protection of the electric company against atmospheric discharges."

    - Classe: BR.I.Elétrica.Tomada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Tomadas de Elétrica."
        es: "Declara que es un requisito relacionado con los enchufes eléctricos."
        en: "Declare that it is a Requirement related to Power Outlets."

    - Classe: BR.I.Esgoto.Caixa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Caixas de Esgoto."
        es: "Declara que es un requisito relacionado con las cajas de desagües."
        en: "Declare that it is a Requirement related to Sewage Boxes."

    - Classe: BR.I.Equipamento.Sanitário
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Equipamentos e aparelhos sanitários."
        es: "Declara que es un requisito relacionado con equipamientos y piezas sanitarias."
        en: "Declare that it is a Requirement related to sanitary equipment and appliances."

    - Classe: BR.I.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a elementos de Luminotécnica."
        es: "Declara que es un requisito relacionado con las técnicas de iluminación."
        en: "Declare that it is a Requirement related to lighting technics."

    - Classe: BR.I.Tubulação.Conexão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Conexões para tubulações de esgoto, hidráulica, pluviais, etc."
        es: "Declara que es un requisito relacionado con las conexiones para tuberías de desagües, hidráulica, aguas pluviales, etc. etc."
        en: "Declare that it is a Requirement related to Connections for sewage, plumbing, stormwater pipes, etc."

    - Classe: BR.I.Tubulação.Válvula
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Válvulas e Registros para tubulações de esgoto, hidráulica, pluviais, etc."
        es: "Declara que es un requisito relacionado con válvulas y registros para tuberías de desagües, hidráulica, aguas pluviales, etc. etc."
        en: "Declare that it is a Requirement related to Valves and Valves for sewage, plumbing, stormwater pipes, etc."

    - Classe: BR.I.Tubulação.Reservatório
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Reservatórios de água ou insumos."
        es: "Declara que es un requisito relacionado con los tanques de agua o insumos."
        en: "Declare that it is a Requirement related to water reservoirs or inputs."

    - Classe: BR.I.Tubulação.Tubo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Tubos de esgoto, hidráulica, pluviais, etc.."
        es: "Declara que es un requisito relacionado con tuberías de desagües, hidráulica, aguas pluviales, etc."
        en: "Declare that it is a requirement related to sewage, hydraulics, stormwater pipes, etc."

    - Classe: BR.I.Incêndio.Combate
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Combate."
        es: "Declara que es un requisito relacionado con la lucha contra incendios."
        en: "Declare that it is a Requirement related to Fire Fighting."

    - Classe: BR.I.Incêndio.Detector
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Detectores."
        es: "Declara que es un requisito relacionado con los detectores de incendio."
        en: "Declare that it is a Requirement related to Fire Detectors."

    - Classe: NBR.U.Fundiária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Fundiária"
        es: "Unidad terrestre"
        en: "Land Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.02 ]"

    - Classe: NBR.U.Agroindustrial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Agroindustrial"
        es: "Unidad agroindustrial"
        en: "Agroindustrial Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.06 ]"

    - Classe: NBR.U.Extractivista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Extractivista"
        es: "Unidad Extractivista"
        en: "Extractivist Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.10 ]"

    - Classe: NBR.U.Industria.de.Transformação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade da Industria de Transformação"
        es: "Unidad industrial de fabricación"
        en: "Manufacturing Industry Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.14 ]"

    - Classe: NBR.U.Saneamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Saneamento"
        es: "Unidad de Saneamiento"
        en: "Sanitation Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.18 ]"

    - Classe: NBR.U.Setor.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade do Setor Elétrico"
        es: "Unidad del Sector Eléctrico"
        en: "Electric Sector Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.22 ]"

    - Classe: NBR.U.Habitação.e.Comercial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Habitação ou Comercial"
        es: "Unidad residencial o comercial"
        en: "Residential or Commercial Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.26 ]"

    - Classe: NBR.U.Infraestrutura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Infraestrutura"
        es: "Unidad de Infraestructura"
        en: "Infrastructure Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.30 ]"

    - Classe: NBR.U.Comercial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Comercial"
        es: "Unidad comercial"
        en: "Commercial Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.34 ]"

    - Classe: NBR.U.Logística.Transporte.Corréio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Logística Transporte ou Corréio"
        es: "Unidad logística, transporte o tráfico"
        en: "Logistics Unit, Transport or Traffic"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.38 ]"

    - Classe: NBR.U.Turismo.Lazer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Turismo Lazer"
        es: "Unidad de Turismo de Ocio"
        en: "Leisure Tourism Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.42 ]"

    - Classe: NBR.U.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Comunicação"
        es: "Unidad de Comunicaciones"
        en: "Communication Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.46 ]"

    - Classe: NBR.U.Atividade.Financeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Financeira"
        es: "Unidad de Actividad Financiera"
        en: "Financial Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.50 ]"

    - Classe: NBR.U.Atividade.Imobiliária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Imobiliária"
        es: "Unidad de Actividad Inmobiliaria"
        en: "Real Estate Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.54 ]"

    - Classe: NBR.U.Atividade.Técnica.Científica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Técnica Científica"
        es: "Unidad de Actividad Técnica Científica"
        en: "Scientific Technical Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.58 ]"

    - Classe: NBR.U.Serviço.Complementar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Serviço Complementar"
        es: "Unidad de Servicio Complementario"
        en: "Complementary Service Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.62 ]"

    - Classe: NBR.U.Administração.Pública
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Administração Pública"
        es: "Unidad de Administración Pública"
        en: "Public Administration Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.66 ]"

    - Classe: NBR.U.Educacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Educacional"
        es: "Unidad educativa"
        en: "Educational Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.70 ]"

    - Classe: NBR.U.Saúde.e.Serviço.Social
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Saúde e Serviço Social"
        es: "Unidad de Salud y Servicios Sociales"
        en: "Health and Social Service Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.74 ]"

    - Classe: NBR.U.Arte.Cultura.e.Esportes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Arte, Cultura ou Esportes"
        es: "Unidad de Arte, Cultura o Deportes"
        en: "Art, Culture or Sports Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.78 ]"

    - Classe: NBR.U.Organização.Social
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Organização Social"
        es: "Unidad de Organización Social"
        en: "Social Organization Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.82 ]"

    - Classe: NBR.U.Atividade.Diplomática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Diplomática"
        es: "Unidad de Actividad Diplomática"
        en: "Diplomatic Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.86 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: NBR15965
        classe: Normativos
        Fatos:
          norma: "NBR 15.965"
          tema: "Normas"
          subtema: "Classificação de Projeto e Construção"
          descrição: "Norma Brasileira para a classificação de objetos da construção"

    - Indivíduo:
        nome: 4U.Parte6
        classe: NBR.Parte
        Fatos:
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Normas"
          subtema: "Parte 6 da NBR 15.965"
          descrição: "Parte 6 - Publicada em 2022"

    - Indivíduo:
        nome: 4U
        classe: NBR.4U
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Normas"
          subtema: "Unidades Espaciais"
          descrição: "Tema 4U - Espacial - Unidades - Derivada de Omniclass Tabela 14"

    - Indivíduo:
        nome: 4U.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades fundiárias e para planejamento territorial"

    - Indivíduo:
        nome: 4U.02.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terrenos"
          categoria.revit: "[ OST_Topography : OST_Toposolid : OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.02.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terreno público"
          categoria.revit: "[ OST_Topography : OST_Toposolid : OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.02.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terreno privado"
          categoria.revit: "[ OST_Topography : OST_Toposolid : OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.02.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terreno estrangeiro"

    - Indivíduo:
        nome: 4U.02.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades de proteção integral"

    - Indivíduo:
        nome: 4U.02.06.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva biológica"

    - Indivíduo:
        nome: 4U.02.06.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Parque nacional"

    - Indivíduo:
        nome: 4U.02.06.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Refúgio de vida silvestre"

    - Indivíduo:
        nome: 4U.02.06.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Monumento natural"

    - Indivíduo:
        nome: 4U.02.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades de uso sustentável"

    - Indivíduo:
        nome: 4U.02.10.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área de proteção ambiental"

    - Indivíduo:
        nome: 4U.02.10.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área de relevante interesse ecológico"

    - Indivíduo:
        nome: 4U.02.10.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Floresta nacional"

    - Indivíduo:
        nome: 4U.02.10.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva extrativista"

    - Indivíduo:
        nome: 4U.02.10.18
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva de fauna"

    - Indivíduo:
        nome: 4U.02.10.22
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva de desenvolvimento sustentável"

    - Indivíduo:
        nome: 4U.02.10.26
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva particular do patrimônio natural"

    - Indivíduo:
        nome: 4U.02.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lotes"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote industrial"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote comercial"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote residencial"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote institucional"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.18
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas relacionada à água"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Costa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Ilha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Zona de enchentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Pantanal/pântano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.22
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas selvagens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.26
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas rurais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas urbanas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área residencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área institucional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas com direitos compartilhados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área com direitos compartilhados para conservação / preservação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área com direitos compartilhados com o governo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área com direito de passagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades para planejamento territorial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Metrópole"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Capital regional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Centro sub-regional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Centro de zona"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.18
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Centro local"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades agropecuárias - produção florestal - pesca e aquicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades da indústria agrícola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de culturas não perenes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de cereais (exceto arroz) - leguminosas e sementes oleaginosas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de arroz"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de vegetais e melões - raízes e tubérculos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de cana-de-açúcar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de tabaco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de safras de fibra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de safras perenes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de uvas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de frutas tropicais e subtropicais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de frutas cítricas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de pomóideas e frutas de caroço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de outras frutas e nozes de árvores e arbustos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de frutas oleaginosas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.26
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de safras de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.30
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de especiarias - culturas aromáticas - medicamentosas e farmacêuticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de sementes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de plantas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.14.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de plantas ornamentais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de apoio à produção agrícola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.18.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de colheita e pós-colheita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.18.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de processamento de sementes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades da indústria pecuária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de gado e búfalos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de cavalos e outros equinos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de camelos e camelídeos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de caprinos e ovinos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de suínos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de aves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.26
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de abelhas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de apoio á produção animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Centro de operações de alimentação de animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Engorda de animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de processamento da produção animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.10.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Matadouro e centro de processamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades de agropecuária mista"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades de caça e captura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.14.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de caça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.14.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de captura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades de comércio e leilões agropecuários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades da indústria florestal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de florestas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de apoio à silvicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de exploração madeireira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de recolha de produtos florestais não lenhosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Estufa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades das indústrias de pesca e aquicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de pesca"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de pesca marinha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de pesca de água-doce"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.x
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de aquicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.02.x
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de aquicultura marinha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.06.x
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de aquicultura de água doce"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de indústrias extrativas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de mineração de carvão e linhito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.02.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de produtos de carvão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.02.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de produtos de linhito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de petróleo cru e gás natural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.06.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de petróleo cru"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.06.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de gás natural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidades de extração de minerais metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de bauxita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de chumbo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cobalto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.14
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cobre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.18
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cromo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.22
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de estanho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.26
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de minério de ferro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.30
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de manganês"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.34
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de nióbio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.38
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de níquel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.42
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de ouro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.46
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de titánio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.50
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de zinco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.54
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de zircônio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.58
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cobre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.62
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de chumbo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de indústria de extração de minerais não-metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de água mineral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de amianto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de barita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.14
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de bentonita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.18
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.22
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de caulim"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.26
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.30
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de diatomito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.34
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de enxofre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.38
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de feldspato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.42
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de fosfato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.46
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de fluorita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.50
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de gipsita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.54
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de grafita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.58
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de magnesita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.62
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de mica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.66
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de sais de potássio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.70
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de quartzo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.74
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de rochas ornamentais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.78
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de sal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.82
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de talco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.86
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de vermiculita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.18
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidades de apoio às indústrias de mineração e extração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades das indústrias de transformação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e fabricação de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e preservação de carne"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e preservação de peixes - crustáceos e moluscos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e preservação de frutas e vegetais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de óleos e gorduras vegetais e animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de laticínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de moagem de grãos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de amidos e produtos de amido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de panificação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de açúcar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cacau - chocolate e confeitaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de macarrão - cuscuz ou produtos farináceos semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.46
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pratos e refeições preparadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.54
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de rações preparadas para animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de refrigerantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de isotônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de bebidas energéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de xarope para elaboração de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de malte - cervejas e chope"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aguardente de cana-de-açúcar - rum ou tafiá"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aguardente de frutas - gim ou genebra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de uísques"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vodcas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aguardente de vinho ou bagaço de uva (conhaque - brande)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vinhos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.46
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de champanha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.50
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de sidra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.54
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vermute"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.58
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais naturais sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.62
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais naturais gaseificadas sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.66
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais com adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.70
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais gaseificadas com adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.74
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de água purificada adicionada de sais e sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.78
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de água purificada gaseificada adicionada de sais e sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos de tabaco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de tabaco combustível"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de charutos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarrilha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo desfiado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo de rola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cachimbo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro kretek"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro de palha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro bidi"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro blunt"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de tabacos não geradores de fumaça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tabaco inalável"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de snus"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo para mascar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de tabaco aquecido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo para narguilé"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de dispositivos eletrônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de preparação e fiação de fibras têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de preparação e fiação de fibras de algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de preparação e fiação de fibras têxteis naturais - exceto algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Fiação de fibras artificiais e sintéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de linhas para costurar e bordar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem de fios de algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem de fios de fibras têxteis naturais - exceto algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem de fios de fibras artificiais e sintéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tecidos de malha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de acabamentos em fios - tecidos e artefatos têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos têxteis - exceto vestuário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos têxteis para uso doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de tapeçaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de cordoaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tecidos especiais - inclusive artefatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de artigos do vestuário e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Confecção de roupas intimas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Confecção de peças do vestuário - exceto roupas íntimas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Confecção de roupas profissionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de acessórios do vestuário - exceto para segurança e proteção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de meias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos do vestuário - produzidos em malharias e tricotagens - exceto meias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de couro e produtos relacionados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de curtimento e outras preparações de couro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos para viagem e de artefatos diversos de couro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos para viagem - bolsas e semelhantes de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de calçados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de calçados de couro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tênis de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de calçados de material sintético"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de partes para calçados - de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de madeira e de suas obras e cortiça - exceto móveis unidade de fabricação de artigos de espadaria e cestaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para desdobramento de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de madeira laminada ou de chapas de madeira compensada - prensada e aglomerada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de estruturas de madeira e de artigos de carpintaria para construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de tanoaria e de embalagens de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de madeira - palha - cortiça - vime e material trançado - exceto móveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de papel e produtos de papel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de celulose e outras pastas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de papel - cartolina e papel-cartão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de papel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cartolina e papel-cartão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de papel - cartolina - papel-cartão e papelão ondulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de papel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de cartolina e papel-cartão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de chapas e de embalagens de papelão ondulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos diversos de papel - cartolina - papel-cartão e papelão ondulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de papel - cartolina - papel-cartão e papelão ondulado para uso comercial e de escritório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de papel para usos doméstico e higiênico-sanitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de impressão e prensagem de mídia gravada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão de jornais - livros - revistas ou outras publicações periódicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão de material de segurança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão de material para uso publicitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de pré-impressão e acabamentos gráficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de pré-impressão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de encadernação e plastificação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de acabamentos gráficos - exceto encadernação e plastificação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de reprodução de materiais gravados em qualquer suporte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de prensagem de mídia sonora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de prensagem de mídia audiovisual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de prensagem de mídia para distribuição de software"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção de coque e de produtos petrolíferos refinados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de coque"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de derivados do petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de refino de petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de derivados do petróleo - exceto produtos do refino"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de biocombustíveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de álcool"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de biocombustíveis - exceto álcool"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção de elementos e produtos químicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos químicos inorgânicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de cloro e álcalis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de intermediários para fertilizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de adubos e fertilizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de gases industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos químicos orgânicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos petroquímicos básicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de intermediários para plastificantes - resinas e fibras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de resinas e elastômeros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de resinas termoplásticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de resinas termofixas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de elastômeros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de fibras artificiais e sintéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de defensivos agrícolas e desinfestantes domissanitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de defensivos agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de desinfestantes domissanitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de sabões - detergentes - produtos de limpeza - cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de sabões e detergentes sintéticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos de limpeza e polimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tintas - vernizes - esmaltes - lacas e produtos afins"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tintas - vernizes - esmaltes e lacas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tintas de impressão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de impermeabilizantes - solventes e produtos afins"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos e preparados químicos diversos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de adesivos e selantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de explosivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de aditivos de uso industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de catalisadores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção de farmacoquímicos e farmacêuticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de farmacoquímicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de medicamentos para uso humano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de medicamentos para uso veterinário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de preparações farmacêuticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos de borracha e material plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pneumáticos e de câmaras-de-ar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de reforma de pneumáticos usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de laminados planos e tubulares de material plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de material plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tubos e acessórios de material plástico para uso na construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos minerais não metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vidro e de produtos do vidro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vidro plano e de segurança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de vidro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de vidro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de concreto - cimento - fibrocimento - gesso ou materiais semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos cerâmicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos cerâmicos refratários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos cerâmicos não refratários para uso estrutural na construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para aparelhamento de pedras e fabricação de outros produtos de minerais não metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para aparelhamento e outros trabalhos em pedras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cal e gesso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção metalúrgica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de ferro-gusa e de ferroligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de ferro-gusa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de ferroligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção siderúrgica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de semiacabados de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de laminados planos de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de laminados longos de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de relaminados - trefilados e perfilados de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tubos de aço - exceto tubos com costura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tubos de aço com costura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de metais não ferrosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de alumínio ou suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de metais preciosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de cobre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de metais não ferrosos ou suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fundição"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fundição de ferro e aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fundição de metais não ferrosos ou suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos de metal - exceto máquinas e equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de estruturas metálicas e obras de caldeiraria pesada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de estruturas metálicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de esquadrias de metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de obras de caldeiraria pesada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tanques - reservatórios metálicos e caldeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tanques - reservatórios metálicos e caldeiras para aquecimento central"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de caldeiras geradoras de vapor - exceto para aquecimento central e para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para forjaria - estamparia - metalurgia do pó e serviços de tratamento de metais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de forjados de aço e de metais não ferrosos e suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de artefatos estampados de metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para realização de serviços de usinagem - solda - tratamento ou revestimento em metais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de cutelaria - de serralheria e ferramentas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de cutelaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de serralheria - exceto esquadrias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de ferramentas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamento bélico pesado - armas e munições"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de equipamentos de informática - eletrônicos e ópticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de componentes eletrônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de informática e periféricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de periféricos para equipamentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos transmissores de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos telefônicos e de outros equipamentos de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos de recepção - reprodução - gravação e amplificação de áudio e vídeo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e instrumentos de medida - teste e controle"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos de medida - teste e controle"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cronômetros e relógios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos eletromédicos e eletroterapêuticos e equipamentos de irradiação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos e instrumentos ópticos - fotográficos e cinematográficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de mídias virgens - magnéticas e ópticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de máquinas - aparelhos ou materiais elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de geradores - transformadores ou motores elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pilhas - baterias e acumuladores elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pilhas - baterias e acumuladores elétricos - exceto para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de baterias e acumuladores para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos para distribuição e controle de energia elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos para distribuição e controle de energia elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de material elétrico para instalações em circuito de consumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fios - cabos e condutores elétricos isolados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de lâmpadas e outros equipamentos de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de eletrodomésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fogões - refrigeradores e máquinas de lavar e secar para uso doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de máquinas e equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de motores - bombas - compressores e equipamentos de transmissão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de motores e turbinas - exceto para aviões e veículos rodoviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos hidráulicos e pneumáticos - exceto válvulas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de válvulas - registros e dispositivos semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de compressores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de transmissão para fins industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos de uso geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos para instalações térmicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas - equipamentos e aparelhos para transporte e elevação de cargas e pessoas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e aparelhos de refrigeração e ventilação para uso industrial e comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos de ar-condicionado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para saneamento básico e ambiental"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tratores e de máquinas e equipamentos para a agricultura e pecuária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tratores agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos para irrigação agrícola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a agricultura e pecuária - exceto para irrigação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas-ferramenta"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos de uso na extração mineral e na construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a prospecção e extração de petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de outras máquinas e equipamentos para uso na extração mineral - exceto na extração de petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tratares - exceto agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para terraplanagem - pavimentação e construção - exceto tratores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos de uso industrial específico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas para a indústria metalúrgica - exceto máquinas-ferramenta"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para as indústrias de alimentos - bebidas e fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a indústria têxtil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para as indústrias do vestuário - do couro e de calçados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para as indústrias de celulose - papel e papelão e artefatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a indústria do plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de veículos motorizados - reboques e carrocerias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de automóveis - camionetas e utilitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de caminhões e ônibus"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cabines - carrocerias e reboques para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para o sistema motor de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para os sistemas de marcha e transmissão de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para o sistema de freios de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para o sistema de direção e suspensão de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de material elétrico e eletrônico para veículos automotores - exceto baterias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de recondicionamento e recuperação de motores para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de outros equipamentos de transporte - exceto veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embarcações ou estruturas flutuantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de veículos ferroviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de locomotivas - vagões e outros materiais rodantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para veículos ferroviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aeronaves e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de turbinas - motores e outros componentes e peças para aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de veículos militares de combate"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de bicicletas e triciclos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de móveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de móveis com predominância de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de móveis com predominância de metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de móveis de outros materiais - exceto madeira e metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de colchões"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos diversos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para a lapidação de gemas e unidade de fabricação de artefatos de ourivesaria e joalheria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de bijuterias e artefatos semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de instrumentos musicais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos para pesca e esporte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de brinquedos e jogos recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de instrumentos e materiais para uso médico e odontológico e de artigos ópticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de escovas - pincéis e vassouras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos e acessórios para segurança e proteção pessoal e profissional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades para manutenção - reparação de máquinas e equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de tanques - reservatórios metálicos e caldeiras - exceto para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de equipamentos eletrônicos e ópticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de máquinas e equipamentos elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de máquinas e equipamentos da indústria mecânica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de veículos ferroviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de embarcações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de equipamentos e produtos não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de máquinas e equipamentos industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de móveis de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de equipamentos não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidades para saneamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estações de tratamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de coleta de rejeitos e reciclagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de tratamento de esgoto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de coleta de rejeites e reciclagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.14
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de tratamento de resíduos industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.18
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de separação de água"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.22
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estações de bombeamento de esgoto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.26
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de coleta e armazenagem de resíduos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Aterros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Aterro de resíduos perigosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Aterro sanitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Centro de processamento de recicláveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidades de apoio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Fossa séptica e campo de drenagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Lagoa séptica e bacia de ajuste"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para a armazenagem de resíduos especiais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.14
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para o manuseio de resíduos animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.18
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para o processamento de resíduos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.22
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para a recuperação de resíduos especiais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.26
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade incineradora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades para produção - armazenamento e distribuição de eletricidade e gás"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usinas de produção de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia nuclear"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia eólica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia solar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina hidrelétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração geotérmica de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.22
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia via gás"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.26
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia via carvão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.30
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia via óleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.34
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina termelétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.38
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de reserva de energia de emergência"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades da malha de distribuição de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Subestação elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Estação de comutação elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Transformador elétrico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Estação de bombeamento de gás natural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Estação de bombeamento genérica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Instalações de armazenamento de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de combustível líquido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de combustível sólido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de gás combustível"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de eletricidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Tanque de armazenamento de líquidos diversos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades de distribuição de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Túnel de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Duto de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Linha de tubulação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Linha de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Túnel de vapor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.22
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Gasoduto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades de produção de gases para aquecimento e refrigeração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de produção de gás para aquecimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de armazenamento de gás para aquecimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de produção de gases para refrigeração e ar condicionado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de armazenamento gases para refrigeração e ar-condicionado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Unidades para habitação - escritórios e comércio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residências unifamiliares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Casa isolada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Casa geminada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Sobrado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Bangaló"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edícula"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Loft"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Mansão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.30
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Quitinete"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.34
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Estúdio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.38
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Ffat"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.42
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Apartamento-padrão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.46
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Apartamento dúpiex"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.50
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Apartamento tríplex"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residências multifamiliares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.06.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residência multifamiliar simples"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.06.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residência multifamiliar complexa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifícios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.10.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício residencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.10.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edificações para escritórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício aaa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício aa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício a"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício bbb"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício bb"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício b"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício c"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifícios de uso misto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso residencial e comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso residencial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso residencial - comercial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso comercial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso industrial e comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso industrial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso industrial - comercial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edificações de uso comerciai misto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Shopping center"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Centro comercial anexo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Comércio de rua"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Centro comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínio residencial horizontal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínio residencial vertical"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínio industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades para infraestrutura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades para circulação de pedestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Acesso para pedestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Calçada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Calçadão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Praça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Largo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades para o assentamento de construções"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.06.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Quarteirão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades da infraestrutura rodoviária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidade de movimentação rodoviária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Acesso para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Viela"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Beco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Cul-de-sac"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Ciclovia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via compartilhada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.26
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via local"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.30
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via coletora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.34
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via arterial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.38
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via de trânsito rápido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.42
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Estrada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.46
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Rodovia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.50
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Acesso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.54
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Marginal viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.58
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Interligação viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.62
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Dispositivo viário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidade de controle de tráfego rodoviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Praça de pedágio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de pesagem para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto policial rodoviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de controle fiscal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de controle sanitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de apoio ao usuário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.26
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Centro de controle operacional - CCO"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem e travessia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem para pedestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem para bicicletas e outros veículos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem para pedestres - bicicletas e outros veículos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Travessia de fauna"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Travessia de gado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades da infraestrutura ferroviária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via de carga pesada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via de carga leve"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via para alta velocidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via para monotrilho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via para levitação magnética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras-de-arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras-de-arte especiais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Ponte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Viaduto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Túnel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Contenção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Aterro estaqueado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passarela"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras de arte correntes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.06.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Bueiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.06.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Galeria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras de terraplanagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.22.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Corte para infraestrutura viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.22.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Aterro para infraestrutura viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades comerciais - de varejo e serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades para o comércio e reparação de veículos automotores e motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de automóveis - camionetas e utilitários novos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de automóveis - camionetas e utilitários usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de automóveis - camionetas e utilitários novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de caminhões novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de reboques e semirreboques novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de ônibus e microônibus novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio sob consignação de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para a manutenção e reparação de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de manutenção e reparação rnecânlca de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de lanternagem ou funilaria e pintura de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de manutenção e reparação elétrica de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de alinhamento e balanceamento de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de lavagem - lubrificação e polimento de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de borracharia para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de instalação - manutenção e reparação de acessórios para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de capotaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio de peças e acessórios para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de peças e acessórios novos para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de pneumáticos e câmaras de ar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de peças e acessórios novos para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de peças e acessórios usados para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de pneumáticos e câmaras de ar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio - manutenção e reparação de motocicletas - peças e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de peças e acessórios para motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de motocicletas e motonetas novas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de motocicletas e motonetas usadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de peças e acessórios novos para motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio sob consignação de motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para a manutenção e reparação de motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades para o comércio por atacado - exceto veículos automotores e motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de matérias-primas agrícolas e animais vivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de café em grão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de soja"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de animais vivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de couros - lãs - peles e outros subprodutos não comestíveis de origem animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de fumo em folha não beneficiado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cacau"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de sementes - flores - plantas e gramas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de sisal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.38
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de matérias-primas agrícolas com atividade de fracionamento e acondicionamento associada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.42
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de alimentos para animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista especializado em produtos alimentícios - bebidas e fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de leite e laticínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cereais e leguminosas beneficiados - farinhas - amidos e féculas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de hortifrutigranjeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de carnes - produtos da carne e pescado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos do fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos alimentícios em geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de produtos de consumo não alimentar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de tecidos - artefatos de tecidos e de armarinho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de artigos do vestuário e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de calçados e artigos de viagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos farmacêuticos para uso humano e veterinário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de instrumentos e materiais para uso médico - cirúrgico - ortopédico e odontológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de artigos de escritório e de papelaria; livros - jornais e outras publicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de equipamentos elétricos de uso pessoal e doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de aparelhos eletrônicos de uso pessoal e doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.38
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de bicicletas - triciclos e outros veículos recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.42
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de móveis e artigos de colchoaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.46
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de artigos de tapeçaria; persianas e cortinas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.50
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de lustres - luminárias e abajures"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.54
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de filmes - cds - dvds - fitas e discos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.58
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos de higiene - limpeza e conservação domiciliar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.62
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de joias - relógios e bijuterias - inclusive pedras preciosas e semipreciosas lapidadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de equipamentos e produtos de tecnologias de informação e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.14.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de computadores - periféricos e suprimentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.14.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de componentes eletrônicos e equipamentos de telefonia e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de máquinas - aparelhos e equipamentos - exceto de tecnologias de informação e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - aparelhos e equipamentos para uso agropecuário; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - equipamentos para terraplanagem - mineração e construção; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas e equipamentos para uso industrial; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - aparelhos e equipamentos para uso odonto-médico-hospitalar; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas e equipamentos para uso comercial; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - aparelhos e equipamentos não especificados anteriormente; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de madeira - ferragens - ferramentas - material elétrico e material de construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de madeira e produtos derivados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de ferragens e ferramentas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de material elétrico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de tintas - vernizes e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de mármores e granitos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de vidros - espelhos e vitrais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista especializado de materiais de construção não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de materiais de construção em geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista especializado em outros produtos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de combustíveis sólidos - líquidos e gasosos - exceto gás natural e glp"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de gás liquefeito de petróleo (glp)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de defensivos agrícolas - adubos - fertilizantes e corretivos do solo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos químicos e petroquímicos - exceto agroquímicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos siderúrgicos e metalúrgicos - exceto para construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de papel e papelão em bruto e de embalagens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de resíduos e sucatas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos da extração mineral - exceto combustíveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de fios e fibras beneficiados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista não especializado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.02.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comercio atacadista de mercadorias em geral - com predominância de produtos alimentícios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.06.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de mercadorias em geral - com predominância de insuetos agropecuários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.10.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de mercadorias em geral - sem predominância de alimentos ou de insumos agropecuários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades para o comércio varejista"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista não especializado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Hipermercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Supermercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Minimercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Mercearia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Armazém"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Lojas de variedades - exceto lojas de departamentos ou magazines"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Lojas de departamentos ou magazines"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Lojas francas (duty free)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de produtos alimentícios - bebidas e fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos de padaria - Laticínio - doces - balas e semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Açougue"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Peixaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de hortifrutigranjeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Tabacaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de mercadorias em lojas de conveniência"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de combustíveis para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de lubrificantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de material de construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de tintas e materiais para pintura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de material elétrico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de vidros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de ferragens - madeira e materiais de construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de equipamentos de informática e comunicação; equipamentos e artigos de uso doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de equipamentos e suprimentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de equipamentos de telefonia e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de eletrodomésticos e equipamentos de audio e vídeo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de móveis - colchoaria e artigos de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de tecidos e artigos de cama - mesa e banho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de instrumentos musicais e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de tapeçaria - cortinas e persianas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de artigos culturais - recreativos e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de livros - jornais - revistas e papelaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de discos - cds - dvds e fitas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos recreativos e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de produtos farmacêuticos - perfumaria e cosméticos e artigos médicos - ópticos e ortopédicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos farmacêuticos - sem manipulação de fórmulas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos farmacêuticos - com manipulação de fórmulas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos farmacêuticos homeopáticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de medicamentos veterinários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos médicos e ortopédicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de óptica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para ❑ comércio varejista de produtos novos não especificados anteriormente e de produtos usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos do vestuário e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de calçados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de viagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de joalheria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de relojoaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de gás liquefeito de petróleo (GLP)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de antiguidades"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de outros artigos usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de outros produtos novos não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.38
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de suvenires - bijuterias e artesanatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.42
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de plantas e flores naturais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.46
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de objetos de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.50
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de animais vivos e de artigos e alimentos para animais de estimação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.54
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos saneantes domissanitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.58
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de fogos de artifício e artigos pirotécnicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.62
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de equipamentos para escritório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.66
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos fotográficos e para filmagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.70
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de armas e munições"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para transportes - armazenagem e correio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para o transporte terrestre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal ferroviário e metroferroviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal ferroviário de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal metroferroviário de passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário coletivo de passageiros - com itinerário fixo - municipal e em região metropolitana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário coletivo de passageiros - com itinerário fixo - intermunicipal - interestadual e internacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Abrigo de transporte coletivo de passageiros - com itinerário fixo - municipal e em região metropolitana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário coletivo de passageiros - sob regime de fretamento - e outros transportes rodoviários não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de carga - exceto produtos perigosos e mudanças - municipal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de carga - exceto produtos perigosos e mudanças - intermunicipal - interestadual e internacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de produtos perigosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Transporte dutoviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.14.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de transporte por tubulações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.14.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de bombeamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal de trens turísticos - teleféricos e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para o transporte aquaviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de cabotagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de cabotagem - carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de cabotagem - passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de longo curso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de longo curso - carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de longo curso - passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação interior"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação interior de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação interior de passageiros em linhas regulares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação de apoio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação de travessia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal aquaviário para passeios turísticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para o transporte aéreo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte aéreo de passageiros regular"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte aéreo de passageiros não regular"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte aéreo de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte espacial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Pista de pouso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Pista de taxiamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.26
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Pátio de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para armazenamento e atividades auxiliares dos transportes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento - carga e descarga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de produtos agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Silo graneleiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Elevador de grãos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de produtos de consumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.26
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.30
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de matéria prima"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.34
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Guarda-móveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade auxiliares dos transportes terrestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de automóveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de caminhões"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de bicicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de veículos movidos à tração animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade auxiliares dos transportes aquaviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Sede da administração da infraestrutura portuária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Sede da administração de terminais aquaviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de agenciamento marítimo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de auxiliares dos transportes aéreos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.14.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de operação dos aeroportos e campos de aterrissagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades relacionadas à organização do transporte de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de comissaria de despachos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de despachantes aduaneiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de agenciamento de cargas - exceto para o transporte marítimo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de organização logística do transporte de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de operação de transporte multimodal - otm"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para correio e outras atividades de entrega"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Agência de correio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Agência do correio nacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Agência de franqueadas e permissionárias do correio nacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de serviço de malote e de entrega"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de serviços de malote não realizados pelo correio nacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de serviços de entrega rápida"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidades para alojamento e alimentação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidades para alojamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Hotel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Pousada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Apart-hotel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.14
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Motel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.18
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Albergues - exceto assistenciais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.22
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Campings"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.26
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Pensões (alojamento)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidades para alimentação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Restaurante e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.02.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Cantina - serviço de alimentação privativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Bar e outros estabelecimentos especializados em servir bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Bar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Taverna"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Microcervejaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Lanchonete - casa de chá - de sucos e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Lanchonete"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Fast-food"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Pastelaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.14
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Sorveteria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.18
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Casa de chá"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.22
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Casa de suco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Serviços de catering - bufê e outros serviços de comida preparada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidade de produção de alimentos preparados preponderantemente para empresas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidade de alimentos preparados preponderantemente para consumo domiciliar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Bufê para eventos e recepções"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades para serviços de informação e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editoras e estúdios de design gráfico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de livros - jornais - revistas e outras atividades de edição"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de livros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de jornais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de revistas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de cadastros - listas e outros produtos gráficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de livros - jornais - revistas e outras publicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de livros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de jornais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de revistas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de cadastros - listas e outros produtos gráficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades cinematográficas - produção de vídeos e de programas de televisão; gravação de som e edição de música"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade cinematográficas - produção de vídeos e de programas de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.02.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio cinematográficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.02.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de filmes para publicidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de pós-produção cinematográfica - de vídeos e de programas de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.06.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de dublagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.06.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de mixagem sonora em produção audiovisual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de distribuição cinematográfica - de vídeo e de programas de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de exibição cinematográfica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de gravação de som e de edição de música"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades para rádio e de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.10.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de rádio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.10.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades para telecomunicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de telecomunicações por fio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de telecomunicações sem fio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de telecomunicações por satélite"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de operadoras de televisão por assinatura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para provedores de acesso às redes de comunicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.22
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para provedores de voz sobre protocolo Internet - voip"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades de prestação de serviços de tecnologia da informação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para desenvolvimento de programas de computador sob encomenda"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para desenvolvimento de web design"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para desenvolvimento e licenciamento de programas de computador customizáveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para consultoria em tecnologia da informação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para suporte técnico - manutenção e outros serviços em tecnologia da informação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades de prestação de serviços de gestão e hospedagem de informações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de tratamento de dados - provedores de serviços de aplicação e serviços de hospedagem na Internet"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Portal - provedor de conteúdo e outros serviços de informação na intemet"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Agência de notícias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades financeiras - de seguros e serviços relacionados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades para serviços financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco múltiplo - com carteira comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Caixa econômica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Crédito cooperativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco cooperativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Cooperativa central de crédito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Cooperativa de crédito mútuo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Cooperativa de crédito rural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco múltiplo - sem carteira comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.22
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco de investimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.26
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco de desenvolvimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.30
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Agência de fomento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de crédito imobiliário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de crédito imobiliário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Associação de poupança e empréstimo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia hipotecária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.38
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Financeira de crédito - financiamento e investimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.42
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Financeira de crédito ao microempreendedor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.46
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco de câmbio e outras instituições de intermediação não monetária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.50
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de arrendamento mercantil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.54
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de capitalização"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de sociedade de participação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Holding de instituições financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Holding de instituições não financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de participação - exceto holdings"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.62
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Fundo de investimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.66
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de fomento mercantil - factoring"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.70
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Seguradora de créditos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.74
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de consórcios para aquisição de bens e direitos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades de seguros - resseguros - previdência complementar e planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia de seguros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia de resseguros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de previdência complementar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.22
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia de planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades auxiliares dos serviços financeiros - seguros - previdência complementar e planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de bolsas e mercados de balcão organizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Bolsa de valores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Bolsa de mercadorias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Bolsa de mercadorias e futuros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de mercados de balcão organizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de títulos - valores mobiliários e mercadorias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de títulos e valores mobiliários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Distribuidora de títulos e valores mobiliários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de câmbio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de contratos de mercadorias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Agência de investimentos em aplicações financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de cartões de crédito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidade auxiliar dos serviços financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de liquidação e custódia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Correspondente de instituições financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Escritório de representações de bancos estrangeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Operadora de cartões de débito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidade auxiliar dos seguros - da previdência complementar e dos planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.18.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Escritório de peritos e avaliadores de seguros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.18.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Escritório de auditoria e consultoria atuarial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.22
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora e agência de seguros - de planos de previdência complementar e de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.26
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de fundos por contrato ou comissão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Unidades para atividades imobiliárias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Unidades para atividades imobiliárias por contrato ou comissão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02.02
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02.06
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Loteadora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02.10
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Urbanizadora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Unidades para gestão e administração da propriedade imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.02
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de gestão da propriedade imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.06
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de administração da propriedade imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.10
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de gestão de condomínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.14
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de administração de condomínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades para atividades profissionais - científicas e técnicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Instalações jurídicas e contábeis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de advocacia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de contabilidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de auditoria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de consultoria tributária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de agência de propriedade industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Cartório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.22.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Registro de imóveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.22.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Registro natural de pessoas físicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades matrizes; unidade de consultoria de gestão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade-sede para administração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade local para administração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de consultoria de gestão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades de arquitetura e engenharia; teste e análise técnica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de arquitetura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de cartografia - topografia e geodésica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de estudos geológicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de desenho técnico para arquitetura e engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de perícia técnica relacionado à segurança do trabalho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de testes e análise técnica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades para desenvolvimento científico e tecnológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento experimental em ciências físicas e naturais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de física"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de química"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de computação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa em nanotecnologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de eletrônica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.30
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa nuclear"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.34
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa das ciências da vida"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.38
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa biomédica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.42
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa biométrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.46
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento agrário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.50
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de perícia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.54
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de materiais tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.58
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de contenção de resíduos tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento experimental em ciências sociais e humanas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento da indústria de manufatura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes e serviço técnico de avaliação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de bebidas e tabaco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de papel - celulose e papelão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.30
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos de petróleo e carvão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.34
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos químicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.38
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de plástico e borracha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.42
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos minerais não metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.46
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de metalurgia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.50
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de metal transformado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.54
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de armamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.58
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de explosivos - munições e tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.62
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de máquinas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.66
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de componentes de propulsão (ou motores - turbinas e transmissão de energia)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.70
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos eletrônicos e computacionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.74
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de eletrodomésticos - equipamentos eletrônicos e componentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.78
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de equipamentos de transporte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.82
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.86
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes espaciais e de mísseis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.90
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de embarcações marinhas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.94
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de automóveis e tanques"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.98
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de equipamentos submarinos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agências de publicidade - vendas e pesquisa de mercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de publicidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de espaços para publicidade externa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de criação de estandes para feiras e exposições"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Promotora de vendas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de marketing direto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Consultoria em publicidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de pesquisa de mercado e pesquisas de opinião pública"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Outras unidades profissionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de design de interiores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de design de produto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de fotografia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Laboratório fotográfico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de filmagens de festas e eventos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de microfilmagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.30
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de tradução - interpretação e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.34
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de escafandria e mergulho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.38
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de agronomia e de consultoria às atividades agrícolas e pecuárias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.42
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de intermediação e agenciamento de serviços e negócios em geral - exceto imobiliários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.46
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de agenciamento de profissionais para atividades esportivas - culturais e artísticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades para atividades administrativas e serviços complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades para locação de ativas não imobiliários e gestão de ativos intangíveis não financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locação de meios de transporte sem condutor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de automóveis sem condutor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de embarcações sem tripulação - exceto para fins recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de aeronaves sem tripulação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locação de objetos pessoais e domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de equipamentos recreativos e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de fitas de vídeo - dvds e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de objetos do vestuário - jóias e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de aparelhos de jogos eletrônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de móveis - utensílios e aparelhos de uso doméstico e pessoal; instrumentos musicais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de material médico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locação de máquinas e equipamentos sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos agrícolas sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos para construção sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de andaimes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos para escritório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos para extração de minérios e petróleo - sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de equipamentos científicos - médicos e hospitalares - sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.26
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de palcos - coberturas e outras estruturas de uso temporário - exceto andaimes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Escritório de gestão de ativos intangíveis não financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades de seleção - agenciamento e locação de mão de obra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de seleção e agenciamento de mão de obra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de locação de mão de obra temporária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de fornecimento e gestão de recursos humanos para terceiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agências de viagens - operador turístico - serviço de reservas e atividades relacionadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agência de viagens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Operador turístico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Serviços de reservas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades de segurança e investigação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de segurança pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de segurança patrimonial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Escritório de investigação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Serviços para edifícios e atividades paisagísticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agência de limpeza de edifícios residenciais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agência de limpeza de escritórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de imunização e controle de pragas urbanas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de manutenção de parques e jardins"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresas de serviços de escritório - de apoio administrativo e outros serviços prestados principalmente às empresas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de serviços de escritório e apoio administrativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.02.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de serviços combinados de escritório e apoio administrativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.02.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Fotocópia - preparação de documentos e outros serviços especializados de apoio administrativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de teleatendimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de organização de eventos - exceto culturais e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de cobrança e informações cadastrais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de envasamento e empacotamento sob contrato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de medição de consumo de energia elétrica - gás e água"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.8
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de emissão de vales-alimentação - vales-transporte e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de gravação de carimbos - exceto confecção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Leiloeiro independente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de levantamento de fundos sob contrato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Casa lotérica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.26
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Sala de acesso à intemet"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da administração pública - defesa e seguridade social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da administração do estado e da política econômica e social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade da administração pública em geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de agência reguladora de atividades de saúde - educação - serviços culturais ou outros serviços sociais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de agência reguladora de atividades econômicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de serviços coletivos prestados pela administração pública"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de relações exteriores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades do legislativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.14.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Câmara de deputados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.14.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Câmara municipal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de justiça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Tribunal de justiça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Tribunal de contas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Fórum de justiça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de segurança e ordem pública"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Corpo de bombeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Delegacia de polícia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de encaminhamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção provisória"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção de imigrantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção juvenil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Prisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.34
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Presídio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da defesa civil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da seguridade social obrigatória"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Abrigo público para pessoas em situação de rua"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.02.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Dormitório masculino ou feminino"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.02.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Dormitório misto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de apoio a desabrigados em desastres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Banheiro público/ducha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de jovens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Orfanato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Lar adotivo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Apartamento de estudante"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Casa de fraternidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de defesa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de forças armadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de comando militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.06.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Escritório de comando militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de bases militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Campo militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Instalação para apoio operacional militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Vestiário militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Prédio-apoio do comércio militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Armazém do comércio militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de centro de treinamento militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de apoio para treinamento militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Instalação para simulações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Área de impacto - manobra e treinamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de tiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de tiro para armas pequenas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de equipes e batalhões"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de explosivos e chamas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Casamata"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de administração militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de pesquisas militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de entregas militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de armas e sobressalentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de mísseis guiados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de munição - explosivos e tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de equipamentos e outros itens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção das instalações militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades educacionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de educação infantil e ensino fundamental"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.02.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de educação infantil - creche - jardim de infância e pré-escola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.02.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de ensino fundamental"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino médio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.06.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de ensino médio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino superior"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Faculdade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Faculdades integradas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.10
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Centro universitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.14
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Universidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.14
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino profissionalizante de nível técnico e tecnológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.14.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola profissionalizante de nível técnico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.14.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola profissionalizante de nível tecnológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino complementar e continuado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de esportes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de dança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.10
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de artes cênicas - exceto dança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.14
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de música"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.18
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de idiomas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.22
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de formação de condutores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.26
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de pilotagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.30
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.34
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de desenvolvimento profissional e gerencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.38
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola preparatória para concursos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de saúde e serviços sociais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de atendimento hospitalar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital para emergências gerais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital pequeno de tratamento básico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade independente para casos críticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade independente para tratamento urgente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital livre para tratamento de câncer"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital de reabilitação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Maternidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.30
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Pronto-socorro gerai"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.34
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Pronto-socorro ortopédico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.38
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Pronto-socorro oftalmológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de atenção ambulatorial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade médica ambulatorial com recursos para realização de procedimentos cirúrgicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade médica ambulatorial com recursos para realização de exames complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade médica ambulatorial restrita a consultas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade odontológica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de vacinação e imunização humana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de reprodução humana assistida"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de serviços de complementação diagnóstica e terapêutica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Laboratórios de anatomia patológica e citológica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Laboratório clínico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diálise e nefrologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de tomografia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por imagem com uso de radiação ionizante - exceto tomografia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de ressonância magnética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por imagem sem uso de radiação ionizante - exceto ressonância magnética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por registro gráfico - ecg - eeg e outros exames análogos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.30
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por métodos ópticos - endoscopia e outros exames análogos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.34
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de quimioterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.38
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de radioterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.42
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de hemoterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.46
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de litotripsia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.50
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de bancos de células e tecidos humanos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório médico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de profissionais da nutrição"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de psicologia e psicanálise"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de fisioterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de terapia ocupacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de fonoaudiologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de terapia de nutrição enteral e parenteral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.30
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de acupuntura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.34
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de podologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de atenção à saúde humana não especificadas anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.18.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de práticas integrativas e complementares em saúde humana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.18.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Banco de leite humano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de assistência a idosos - deficientes físicos - imunodeprimidos e convalescentes prestadas em residências coletivas e particulares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Clínica e residência geriátrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Instituição de longa permanência para idosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de assistência a deficientes físicos - imunodeprimidos e convalescentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Centro de apoio a pacientes com câncer e com aids"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de assistência psicossocial e social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de assistência psicossocial e à saúde a portadores de distúrbios psíquicos - deficiência mental e dependência química"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Orfanato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Albergue assistencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Centro de assistência social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidades para atividades artísticas - culturais - esportivas e recreativas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritórios e ateliês de artes cênicas - espetáculos e atividades complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório para a gestão de espaços para artes cênicas - espetáculos e outras atividades artísticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção teatral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção musical"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de espetáculos de dança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório produção de espetáculos circenses - de marionetes e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de espetáculos de rodeios - vaquejadas e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de sonorização e de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de sonorização e de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.34
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ateliê de artistas plásticos - jornalistas independentes ou escritores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.38
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ateliê de restauração de obras de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Espaços de exibição da produção de artes cênicas - espetáculos e atividades complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Auditório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Teatro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Cinema"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Concha acústica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Circo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Arena para rodeio - vaquejada ou similar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Galeria de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Bibliotecas e arquivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca infantil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca audiovisual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca acadêmica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Arquivo histórico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museus e centros de ciências"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu de história"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu de ciência e tecnologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu para crianças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de ciências"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Planetário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Observatório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidades de observação da natureza"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Parque ecológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Jardim botânico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Horto florestal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Parque zoológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Monumentos e memoriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Histórico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Arquitetônico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Casas de apostas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.26.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Bingo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.26.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Corrida da cavalos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidades para atividades esportivas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de tênis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de squash"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de raquetebol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de basquete"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de futebol americano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de futebol de salão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de beisebol ou softbol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de vôlei"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.34
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio poliesporkivo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo e estádio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo de golfe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo pitch and putt"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo de minigolfe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Estádio de futebol americano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Estádio de futebol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Estádio de beisebol ou softbol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro - salão e clube"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação aquática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de treinamento esportivo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação atlética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação não atlética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação multiuso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de mergulho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de bilhar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de jogos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.34
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de oficiais militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.38
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube e centro de convivência militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.42
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de recreação esporte e lazer"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.46
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de tiro ao alvo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.50
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de golfe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de musculação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de artes marciais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de boxe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de ginástica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidade de produção e promoção de eventos esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.18.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de eventos esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.18.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de promoção de eventos esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidade de recreação e lazer"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Área de recreação infantil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Área de recreação multiuso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Parque de diversões e parque temático"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Discoteca - danceteria - salão de dança e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de boliche"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de jogos de sinuca - bilhar e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de jogos eletrônicos recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de organizações associativas - prestação de serviços - manutenção e cuidados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sindicatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.02.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede do sindicato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Associações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.06.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede da associação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Conselhos de classe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.10.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede do conselho de classe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de agremiações políticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.14.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede de partido político"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades religiosas e espirituais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Centro religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Centro de educação religiosa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Monumento ou ícone religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Local de peregrinação religiosa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Retiro religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Retiro espiritual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficinas para reparação e manutenção de equipamentos de informática e comunicação e de objetos pessoais e domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de computadores e de equipamentos periféricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de equipamentos de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de objetos e equipamentos pessoais e domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de equipamentos eletroeletrônicos de uso pessoal e doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de calçados - bolsas e artigos de viagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Chaveiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.26
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de relógios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.30
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de bicicletas - triciclos e outros veículos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.34
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de artigos do mobiliário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de atenção e cuidados pessoais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Lavanderia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Tinturaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Toalheiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Salão de cabeleireiro - manicure e pedicure"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Estúdio de tatuagem e colocação de piercing"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sauna e banhos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.26
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidade de exploração de máquinas de serviços pessoais acionadas por moeda"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.30
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Agência matrimonial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.30
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de atenção e cuidados a animais domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.30.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Alojamento de animais domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.30.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Higiene e embelezamento de animais domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades funerárias e serviços relacionados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Necropsia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidade de somatoconservaçáo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Funerária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Velório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Crematório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Cemitério"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.22.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Cemitério horizontal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.22.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Cemitério vertical"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Unidades para representações diplomáticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Missões diplomáticas permanentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.02.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Embaixadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Repartições consulares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Consulado geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.06
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Consulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.10
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Vice-consulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.14
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Consulado honorário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.10
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Unidade específicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.10.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Escritório de representação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.10.06
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Escritório financeiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

---
