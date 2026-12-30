---
type: NBR15965_4A
título: Arquivo de consulta do tema NBR15965_4A
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:17:24
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:59:06"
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

    - Classe: NBR.A.Área.Classificada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Área Classificada"
        es: "Área clasificada"
        en: "Classified Area"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: NBR.A.Limite.Político
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Limite Político"
        es: "Límite político"
        en: "Political Limit"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01.13 ]"

    - Classe: NBR.A.Ambiente.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Natural"
        es: "Entorno natural"
        en: "Natural Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.04 ]"

    - Classe: NBR.A.Ambiente.Genérico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Genérico"
        es: "Entorno genérico"
        en: "Generic Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.07 ]"

    - Classe: NBR.A.Andar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Andar"
        es: "Camina"
        en: "Walk"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.07.10 ]"

    - Classe: NBR.A.Andar.Elevado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Andar Elevado"
        es: "Suelo elevado"
        en: "Raised Floor"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.07.13 ]"

    - Classe: NBR.A.Ambiente.Rebaixado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Rebaixado"
        es: "Entorno reducido"
        en: "Lowered Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.07.16 ]"

    - Classe: NBR.A.Ambiente.de.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente de Parede"
        es: "Entorno de muro"
        en: "Wall Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.10 ]"

    - Classe: NBR.A.Ambiente.Técnico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Técnico"
        es: "Entorno técnico"
        en: "Technical Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13 ]"

    - Classe: NBR.A.Ambiente.Hidrossanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Hidrossanitário"
        es: "Entorno hidrosanitario"
        en: "Hydrosanitary Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.13 ]"

    - Classe: NBR.A.Ambiente.Apoio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Apoio"
        es: "Apoyo al medio ambiente"
        en: "Environment Support"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.16 ]"

    - Classe: NBR.A.Ambiente.Cobertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Cobertura"
        es: "Cobertura ambiental"
        en: "Environment Coverage"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.34.01 ]"

    - Classe: NBR.A.Circulação.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Circulação Vertical"
        es: "Circulación vertical"
        en: "Vertical Circulation"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.16 ]"

    - Classe: NBR.A.Circulação.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Circulação Horizontal"
        es: "Circulación horizontal"
        en: "Horizontal Circulation"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.16.04 ]"

    - Classe: NBR.A.Veicular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Veicular"
        es: "Vehículos"
        en: "Vehicular"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.16.10.07 ]"

    - Classe: NBR.A.Ambiente.Articulador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Articulador"
        es: "Entorno articulado"
        en: "Articulating Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.16.16 ]"

    - Classe: NBR.A.Ambiente.Residencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Residencial"
        es: "Entorno residencial"
        en: "Residential Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.19 ]"

    - Classe: NBR.A.Ambiente.Ensino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Ensino"
        es: "Entorno de enseñanza"
        en: "Teaching Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.22 ]"

    - Classe: NBR.A.Ambiente.Lazer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Lazer"
        es: "Entorno de ocio"
        en: "Leisure Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.25 ]"

    - Classe: NBR.A.Ambiente.Governamental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Governamental"
        es: "Entorno Gubernamental"
        en: "Government Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.28 ]"

    - Classe: NBR.A.Ambiente.Artístico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Artístico"
        es: "Entorno artístico"
        en: "Artistic Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.31 ]"

    - Classe: NBR.A.Ambiente.Cultural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Cultural"
        es: "Entorno cultural"
        en: "Cultural Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.34 ]"

    - Classe: NBR.A.Ambiente.Religioso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Religioso"
        es: "Entorno religioso"
        en: "Religious Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.37 ]"

    - Classe: NBR.A.Ambiente.Controlado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Controlado"
        es: "Entorno controlado"
        en: "Controlled Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.40 ]"

    - Classe: NBR.A.Ambiente.Hospitalar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Hospitalar"
        es: "Entorno hospitalario"
        en: "Hospital Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43 ]"

    - Classe: NBR.A.Ambiente.Laboratorial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Laboratorial"
        es: "Entorno de laboratorio"
        en: "Laboratory Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.46 ]"

    - Classe: NBR.A.Ambiente.Comercial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Comercial"
        es: "Entorno comercial"
        en: "Commercial Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.49 ]"

    - Classe: NBR.A.Ambiente.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Serviço"
        es: "Servicio de Medio Ambiente"
        en: "Environment Service"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.52 ]"

    - Classe: NBR.A.Ambiente.Fab
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Fab"
        es: "Entorno Fab"
        en: "Fab Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.55 ]"

    - Classe: NBR.A.Ambiente.Contenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Contenção"
        es: "Entorno de contención"
        en: "Containment Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.58 ]"

    - Classe: NBR.A.Ambiente.Depósito
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Ambientes
      Definição:
        pt: "Ambiente Depósito"
        es: "Entorno de almacén"
        en: "Warehouse Environment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.61 ]"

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
        nome: 4A.Parte6
        classe: NBR.Parte
        Fatos:
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Normas"
          subtema: "Parte 6 da NBR 15.965"
          descrição: "Parte 6 - Publicada em 2022"

    - Indivíduo:
        nome: 4A
        classe: NBR.4A
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Normas"
          subtema: "Classificação de Áreas, Ambientes e Zonas"
          descrição: "Tema 4A - Espacial de ambientes - Derivada da Tabela 13 de Omniclass"

    - Indivíduo:
        nome: 4A.01
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaços para classificação legal e geopolítica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaços delimitadores de propriedade dentro de uma unidade"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.01
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área útil"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.04
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área privativa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.07
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área de uso comum"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.10
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área edificável"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.13
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área de projeção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.16
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área de recuo ou afastamento frontal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.01.19
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área de afastamento lateral ou fundo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.04
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaços de domínio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.04.01
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Faixa de servidão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.04.04
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Área de domínio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.04.07
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Comodato"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.04.10
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaço aéreo de servidão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.04.13
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaço de mineração de servidão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.07
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaços de preservação ambiental"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.07.01
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "APP - Área de Preservação Permanente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.07.04
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "UC - Unidade de Conservação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.07.07
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "RPPN - Reserva Privada de Patrimônio Natural"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.07.10
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "APA - Área de Preservação Ambiental"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.10
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "Espaços de preservação histórico-cultural"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.10.01
        classe: NBR.A.Área.Classificada
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Áreas classificadas"
          descrição: "APAC - Área de Preservação Ambiental e Cultural"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.13
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Limites locais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.13.01
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Distrito"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.13.04
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Vizinhança"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.13.07
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Campus"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.13.10
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Cercania"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.13.13
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Base"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.16
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Limites municipais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.16.01
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Vilarejo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.16.04
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Cidade"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.19
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Limites extramunicipais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.19.01
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "País"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.19.04
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Região"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.19.07
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Estado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.19.10
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Provinda"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.01.19.13
        classe: NBR.A.Limite.Político
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Limites Políticos administrativos"
          descrição: "Nação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Espaços para classificação topográfica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Espaços topográficos inclinados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.01
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Vale"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.04
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Canal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.07
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Platô"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.10
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Colina"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.13
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Cume"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.16
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Pico da montanha"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.01.19
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Berma"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.04
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Espaços topográficos planos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.04.01
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Planície"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.04.04
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Campo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.04.07
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Lago"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Transições topográficas entre terra e água"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.01
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Península"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.04
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Promontório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.07
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Canal de acesso"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.10
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Baía"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.13
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Costa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.16
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Ilha"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.07.19
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Lagoa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Espaços topográficos de água"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.01
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Oceano"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.04
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Lago artificial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.07
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Lago"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.10
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Represa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.13
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Riacho"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.16
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Rio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.04.10.19
        classe: NBR.A.Ambiente.Natural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambiente Natural"
          descrição: "Mar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaços genéricos para facilitar projeto e construção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.01
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Módulos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.01.01
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Módulo de planejamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.01.04
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Módulo de estrutura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.01.07
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Módulo proporcional"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.04
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaços livres"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.04.01
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaço livre operacional"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.04.04
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaço livre acessível"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.04.07
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaço livre de serviço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.07
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaços de tolerância"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.07.01
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaço de tolerância de planejamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.07.04
        classe: NBR.A.Ambiente.Genérico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaço de tolerância de construção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.10
        classe: NBR.A.Andar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Níveis"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.10.01
        classe: NBR.A.Andar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Pavimento"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.10.04
        classe: NBR.A.Andar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Piso"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.10.07
        classe: NBR.A.Andar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Andar"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.10.10
        classe: NBR.A.Andar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Embasamento"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.10.13
        classe: NBR.A.Andar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Atiço"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.13
        classe: NBR.A.Andar.Elevado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Espaços elevados"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.13.01
        classe: NBR.A.Andar.Elevado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Andares"
          descrição: "Mezzanino"
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcBuildingStorey ]"

    - Indivíduo:
        nome: 4A.07.13.04
        classe: NBR.A.Andar.Elevado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Balcão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.13.07
        classe: NBR.A.Andar.Elevado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Plataforma"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.16
        classe: NBR.A.Ambiente.Rebaixado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Espaços rebaixados e escavados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.07.16.01
        classe: NBR.A.Ambiente.Rebaixado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços genéricos"
          descrição: "Poço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.10
        classe: NBR.A.Ambiente.de.Parede
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de paredes"
          descrição: "Espaços de paredes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.10.01
        classe: NBR.A.Ambiente.de.Parede
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de paredes"
          descrição: "Espaços de paredes externas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.10.04
        classe: NBR.A.Ambiente.de.Parede
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de paredes"
          descrição: "Espaços de paredes internas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Espaços técnicos e funcionais em edificações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Espaços verticais não ocupados de infraestrutura e serviços"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.01
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Poço do elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.04
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Base do elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.07
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Cabine do elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.10
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Casa de máquinas do elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Duto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.01
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Duto do elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.04
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Duto mecânico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.07
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Duto de serviço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.10
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Chaminé"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.13
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Shaft de distribuição de energia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.16
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Shaft de distribuição de dados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.19
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Shaft de distribuição de gás"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.01.13.22
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Shaft de distribuição de hidráulica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Espaços horizontais não ocupados de infraestrutura e serviços"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04.01
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Rede de distribuição de energia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04.04
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Rede de dados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04.07
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Rede de distribuição de gás"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04.10
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Distribuição de líquidos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04.13
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Rede de distribuição de esgoto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.04.16
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Zona de distribuição de ar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Espaços vazios e sem passagem de infraestrutura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.01
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Poço de iluminação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.04
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Poço de ventilação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.x
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Salas de controle"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.01.x
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Centro de controle de incêndio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.04.x
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Guarita"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.07.x
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Portaria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.07.10.x
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Sala de segurança"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.10
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Docas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.10.01
        classe: NBR.A.Ambiente.Técnico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços técnicos"
          descrição: "Doca de carga e descarga"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Sanitários"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.01
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Sanitário masculino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.04
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Sanitário feminino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.07
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Sanitário de uso misto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.10
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Sanitário pcd"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.13
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Vestiário unissex"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.16
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Vestiário feminino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.19
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Vestuário masculino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.13.22
        classe: NBR.A.Ambiente.Hidrossanitário
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços hidrossanitários"
          descrição: "Lavabo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Áreas técnicas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.01
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaço de equipamentos de refrigeração"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.04
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de fornalha"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.07
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de incinerador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.10
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de combustíveis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.13
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de gases"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.16
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Armazenagem de líquidos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.19
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Uso - distribuição e mistura de líquidos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.22
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Casa de bombas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.22.01
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Casa de bombas de incêndio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.22.04
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Casa de bombas de piscina"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.26
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Controle de hidrogênio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.29
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de comando e medição elétrica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.32
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de equipamento de manobra"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.35
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala de telecomunicações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.38
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Cabine para transformador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.41
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Centro de medição"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.44
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Cavidade"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.47
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Pavimento técnico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.16.50
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Laje técnica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.19
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaços de lixo e reciclagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.19.01
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Armazém de materiais perigosos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.19.04
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Armazém de lixo orgânico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.19.07
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Armazém de lixo reciclável"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.19.10
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Composteira"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaços de apoio de serviços do edifício"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.01
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Escritório do síndico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.04
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Sala da administração"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.07
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaço de funcionários"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.10
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Área da oficina"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.13
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Câmara de acesso"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.16
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaço de manutenção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.19
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaço entre revestimento e alvenaria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.22
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaço sob isolamento térmico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.25
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaço do sótão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.22.28
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Plenum ou retorno"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.25
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Plataformas de equipamentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.28
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaços de entreforro"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.31
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaços em conversão de uso"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.34
        classe: NBR.A.Ambiente.Apoio
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços de apóio"
          descrição: "Espaços de cobertura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.34.01
        classe: NBR.A.Ambiente.Cobertura
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Coberturas"
          descrição: "Cobertura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.34.04
        classe: NBR.A.Ambiente.Cobertura
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Coberturas"
          descrição: "Terraço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.34.07
        classe: NBR.A.Ambiente.Cobertura
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Coberturas"
          descrição: "Laje impermeabilizada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.34.10
        classe: NBR.A.Ambiente.Cobertura
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Coberturas"
          descrição: "Área para antenas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.13.34.13
        classe: NBR.A.Ambiente.Cobertura
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Coberturas"
          descrição: "Heliponto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Espaços de circulação e permanência transitória em edificações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Espaços de circulação primária vertical"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01.01
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Elevador de passageiros"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01.04
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Elevador social"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01.07
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Elevador de serviços"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01.10
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Elevador montacarga"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01.13
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Elevador de carga"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.01.16
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Plataforma elevatória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.04
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Escada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.04.01
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Escada enclausurada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.04.04
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Escada de emergência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.04.07
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Escada de uso comum"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.04.10
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Escadaria monumental"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.04.13
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação vertical"
          descrição: "Escada rolante"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.01.07
        classe: NBR.A.Circulação.Vertical
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Rampa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.04
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Espaços de circulação primária horizontal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.04.01
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Corredor"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.04.07
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Saguão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.04.10
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Passagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.04.13
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Esteira rolante"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.07
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Espaços de circulação externa de pedestres"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.07.01
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Caminho"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.07.04
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Calçada externa em edificação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Espaços de estacionamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.01
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Rampa e circulação de estacionamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.04
        classe: NBR.A.Circulação.Horizontal
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Circulação horizontal"
          descrição: "Controle de acesso de estacionamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.07
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Vaga de estacionamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.07.01
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Vaga de estacionamento pcd"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.07.04
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Vaga de estacionamento para idosos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.07.07
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Vaga de estacionamento carga de descarga"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.07.10
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Vaga de estacionamento para veículos de serviço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.10.07.10.x
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Vaga de estacionamento para veiculos híbridos ou elétricos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.13
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Espaços de circulação de veículos na área externa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.13.01
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Rua na parte externa de edificações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.13.13
        classe: NBR.A.Veicular
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Veiculares e estacionamento"
          descrição: "Porte-cochère"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços de circulação transitória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Portal de entrada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Hall"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.04.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Hall de entrada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.04.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Hall do elevador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.04.07
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Hall do elevador de carga"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.07
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Recepção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.10
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Vestíbulo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.13
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Antessala"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.16
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço de embarque"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.19
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço de desembarque"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.22
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço de embarque e desembarque"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.25
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Antecâmara"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.28
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Air lock ou compartimento de bloqueio de ar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.31
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço da porta de segurança"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.34
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço da ponte de embarque ou desembarque de passageiros em aeronaves"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.37
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Galeria para circulação de pedestres"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.40
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Átrio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.16.43
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Nave"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.19
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços anexos de circulação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.19.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Arcada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.19.07
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Jardim interno"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.19.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Claustro (inclui: jardim interno com arcada)"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.22
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços conectares de circulação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.22.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço para passadiço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.22.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço para passarela"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.25
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços de circulação secundária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.25.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaço para porta reversa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.28
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços de uso restrito"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.28.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Corredor controlado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.28.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Acesso de serviços controlado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.31
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços de interseções e nós"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.31.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Encruzilhada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.31.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Cruzamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.31.10
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Bifurcação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Espaços externos de permanência transitória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.01
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Pátio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.04
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Quintal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.07
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Claraboia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.10
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Gramado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.13
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Sacada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.16
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Gazebo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.16.34.19
        classe: NBR.A.Ambiente.Articulador
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Articuladores"
          descrição: "Treliçado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Espaços residenciais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Espaços de permanência prolongada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.01
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Dormitório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.04
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Suíte"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.07
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Sala de estar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.10
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Sala de jantar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.13
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Sala de almoço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.16
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Sala de estudo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.19
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Escritório residencial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.22
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Copa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.25
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Cozinha"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.28
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Varanda"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.28.01
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Varanda gourmet"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.31
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Área de lazer"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.01.34
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Churrasqueira"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Espaços de permanência transitória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.01
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Área de serviço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.04
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Lavanderia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.07
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Banheiro residencial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.10
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Circulação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.13
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Garagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.16
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Depósito residencial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.04.19
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Despensa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.07
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Espaços especiais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.07.01
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Sótão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.07.04
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Closet"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.07.07
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Jardim ou orquidário residencial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.19.07.10
        classe: NBR.A.Ambiente.Residencial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços residenciais"
          descrição: "Biblioteca residencial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaços para ensino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaços para descanso em espaços de ensino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.01.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de descanso"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaços de salas de aula e leitura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula para o ensino infantil"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01.04
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula para o ensino fundamental"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01.07
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula para o ensino médio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01.10
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula para o ensino superior"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01.13
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula para o ensino profissionalizante"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.01.16
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de aula para o ensino complementar e continuado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.04
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Auditório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.04.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Auditório da assembleia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.04.04
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Auditório (assentos fixos)"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.07
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de seminários"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.04.10
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Exedra"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Laboratórios de ensino"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Laboratório de ensino aberto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07.04
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Laboratório de física"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07.07
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Laboratório de astronomia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07.10
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Laboratório de pesquisa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07.13
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Laboratório de informática"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.07.16
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Área de serviço do laboratório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.10
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaços de treinamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.10.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Carpintaria ou metalurgia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.10.04
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaço de apoio de treinamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.10.07
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaço de educação religiosa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.13
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Espaços de estudo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.22.13.01
        classe: NBR.A.Ambiente.Ensino
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para ensino"
          descrição: "Sala de estudos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaços para lazer"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadras"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de tênis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de squash"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de raquetebol"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.10
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de basquete"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.13
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de futebol americano"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.16
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de futebol de salão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.19
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de beisebol ou softbof"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.22
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de vôlei"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.22.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra de vôlei de areia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.01.25
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Quadra poliesportiva"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Piscinas e raias"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.04.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Piscina olímpica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.04.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Piscina semiolímpica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.04.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Raia para treinamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.04.10
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Tanque de mergulho"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pistas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista para a prática de golfe"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de esqui"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Písta de skate"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.10
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de patinação no gelo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.13
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de boliche"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.16
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de corrida"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.19
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de atletismo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.22
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de corrida a cavalo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.07.25
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de corrida de automóveis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.10
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaços de apoio e suporte para esportes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.10.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Abrigo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.10.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço para postes de iluminação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.10.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sala de imprensa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.10.10
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço para placares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.10.13
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Arquibancada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaços para esportes individuais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço com superfícies rígidas para a prática de esportes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Área de prática de golfe"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.13
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Baia para prática de golfe"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.19
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço de apoio ao campo de golfe"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.25
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Ringue de boxe"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.31
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Tablado de lutas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.37
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Octógono"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.43
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Área de arremesso de dardos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.49
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Área de treinamento de circuito"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.55
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sala de exercícios"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.61
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sala de musculação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.67
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sala de pilates"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.73
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sala de spinning"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.79
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Estúdio aeróbico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.8
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Parede de escalada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.91
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço para a prática de arvorismo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.13.97
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de patinação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaços de lazer e recreação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Estande de tiro"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Playground"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.07
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Salão de jogos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.10
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Mesa de jogos de azar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.13
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço para atração de parque de diversões"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.16
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaço para desfile"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.19
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Ambiente visual computadorizado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.22
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Pista de dança"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.25
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Solário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.28
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Jardim zen"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.16.31
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sauna"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.19
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Espaços de descanso em espaços para lazer"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.19.01
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Área de descanso em espaços para lazer"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.25.19.04
        classe: NBR.A.Ambiente.Lazer
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Espaços para lazer"
          descrição: "Sala de descanso em espaços para lazer"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaços governamentais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaços do poder judicial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaço do fórum de justiça"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01.01
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Bancada do júri"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01.04
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Sala do júri"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01.07
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Bancada do juiz"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01.10
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Sala de evidências criminais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01.13
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaço de reunião do júri"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.01.16
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Bancada de testemunhas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.04
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaço do gabinete do juiz"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.04.01
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Câmara judicial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.04.04
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Área do assistente do juiz"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.07
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Sala ou área de vestimentas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.10
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Sala de audiência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.01.13
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Sala de depoimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.04
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaços legislativos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.04.01
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Espaço do parlamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.28.04.04
        classe: NBR.A.Ambiente.Governamental
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Governamentais"
          descrição: "Sala de audiências legislativas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaços artísticos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaços de apresentações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.01
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Teatro ao ar livre"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaço de teatro fechado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04.01
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Palco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04.04
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Poço da orquestra"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04.07
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Área de ensaio de apresentações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04.10
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Cabine de locução"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04.13
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Salão de apresentações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.01.04.16
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaço de treinamento da banda"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.04
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaços de audiência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.04.01
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Antessala de plateia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.04.04
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Área de plateia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.04.07
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Grupo de assentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.04.10
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Fila de assentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.04.13
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Área de assentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.07
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaços de apoio de apresentações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.07.01
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Cabine de projeção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.07.04
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Passarela"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.07.07
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Coxia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.31.07.10
        classe: NBR.A.Ambiente.Artístico
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Artísticos"
          descrição: "Espaço da tela de projeção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Espaços para museus e bibliotecas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.01
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Espaços para museus"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.01.01
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Acervo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.01.04
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Sala multimidia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.01.07
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Área administrativa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.01.10
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Área comercial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.04
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Espaços para bibliotecas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.04.01
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Acervo bibliográfico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.04.04
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Sala de pesquisa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.34.04.07
        classe: NBR.A.Ambiente.Cultural
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Culturais"
          descrição: "Área de leitura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaços religiosos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaços de adoração"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.01
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Capela de meditação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.04
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Altar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.07
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaço de reflexão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.10
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaço de benção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.13
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Capela"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.16
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Mirabe"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.19
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Templo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.22
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Santuário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.25
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Confessionário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.28
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Arca"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.31
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Berna"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.34
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Tabernáculo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.37
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Púlpito"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.01.40
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Coro"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.04
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaços de cerimonial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.04.01
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaço nupcial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.04.04
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Batistério"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.04.07
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaço de circuncisão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.04.10
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Cátedra"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.37.07
        classe: NBR.A.Ambiente.Religioso
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Espaços de procissão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.40
        classe: NBR.A.Ambiente.Controlado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambientes controlados"
          descrição: "Espaços para ambientes controlados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.40.01
        classe: NBR.A.Ambiente.Controlado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambientes controlados"
          descrição: "Câmaras anecoicas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.40.04
        classe: NBR.A.Ambiente.Controlado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambientes controlados"
          descrição: "Espaços para contenção de materiais perigosos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.40.07
        classe: NBR.A.Ambiente.Controlado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambientes controlados"
          descrição: "Salas limpas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.40.10
        classe: NBR.A.Ambiente.Controlado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambientes controlados"
          descrição: "Câmaras de temperatura e pressão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.40.13
        classe: NBR.A.Ambiente.Controlado
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Ambientes controlados"
          descrição: "Espaços para datacenters"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de saúde"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de exames genéricos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame com isolamento de infecção por via aérea"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame com isolamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de obstetrícia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de pediatria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame com ambiente de isolamento preventivo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.01.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de podologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala segura de exame"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de triagem de peso ou altura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.01.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala segura de observação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de cuidados hospitalares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Antecâmara com isolamento de infecção por via aérea"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Antecâmara com isolamento preventivo de imunodeprimidos em hospitais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Antecâmara com isolamento preventivo em unidades de saúde mental"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de parto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de recuperação pós-parto"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de sistemas de tecnologia da informação médica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Berçário de recém-nascidos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Berçário da uti neonatal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço da unidade de transporte do berçário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Berçário - isolamento de infecção por via aérea"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Berçário - observação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Berçário - cuidados especiais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente com distúrbios mentais leves"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente com distúrbios mentais leves - bariátrico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente com isolamento de infecção por via aérea"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de inalação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente de tratamento intensivo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente de tratamento intensivo com isolamento de infecção por via aérea"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente de tratamento intensivo com ambiente de isolamento preventivo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de isolamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente monitorado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto individual de paciente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de paciente com ambiente de isolamento preventivo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de seclusão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto individual transitório de paciente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.04.37.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto duplo de paciente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de apoio a serviços multimédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de armazenagem geral de roupa limpa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Depósito de elementos limpos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Depósito de instrumentos limpos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Consultório de paciente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Consultório ou atendimento de saúde mental"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Depósito de equipamentos médicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Arquivo médico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de materiais sujos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de limpeza de materiais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala multiuso de saúde mental com sala de controle"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Posto de ressuscitação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.07.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala quieta"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Áreas de trabalho da enfermagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.10.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Posto de enfermagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.10.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Posto de enfermagem ou centro de comunicação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.10.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Posto avançado de enfermagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.10.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de triagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de diagnóstico por imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos angiográficos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de densitometria óssea"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de tomografia computadorizada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de simulação de tomografia computadorizada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiologia cistoscópica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiografia principal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de mamografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Posto móvel de diagnóstico por imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame por ressonância magnética"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de sistema de imagem por ressonância magnética"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de pet ou et"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de simulação pet ou ct"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiografia torácica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiografia ou fluoroscopia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiografia ou tomografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de sistemas computadorizados de radiologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de rnamografia por estereotaxia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de ultrassom"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de ultrassom ou tomografia da coerência ótica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.13.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de scanner de corpo inteiro"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de apoio de diagnóstico por imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle angiográfico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de instrumentos angiográficos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de procedimentos angiográficos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de componentes de sistemas angiográficos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de coleta de prata - diagnóstico por imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de leitor radiológico computadorizado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de processamento de imagem computadorizada - diagnóstico por imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Raio X - espaço de armazenamento de imagens digitais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de controle de tomografia computadorizada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de equipamento e energia de tomografia computadorizada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de qualidade de imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de leitura de imagens"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Raio X - espaço de armazenamento de filme"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de processamento mamográfico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Filme de raio x - espaço de processamento à luz do dia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de ressonância magnética"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de equipamentos de ressonância magnética"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de visualização de ressonância magnética"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de pet ou ct"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle radiográfico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala radiográfica escura"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de radiologia ou medicina à distância"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de visualização ou consulta - diagnóstico por imagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.16.70
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Raio X - espaço para unidade móvel"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de diagnóstico e terapia de radiação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de calibração de equipamentos - diagnóstico e terapia de radiação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de física da saúde"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala componente do acelerador linear"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Labirinto de entrada do acelerador linear"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala do acelerador linear"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle do acelerador linear"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de armazenamento de lixo radioativo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de calibração de doses para medicina nuclear"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de medicina nuclear"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de espera de pacientes radioativados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparo de paciente ou captação da tireoide"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de planejamento de dosimetria de radiação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Radiofarmácia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de fixação de carrinho de rádio"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Radioterapia - oficina de fabricação de moldes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.19.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de estoque e manuseio de materiais radioativos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de tratamento e diagnósticos cardiopulmonares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de braquiterapia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de instrumentos de cateter cardíaco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de componentes para cateter cardíaco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de cateter cardíaco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de cateter cardíaco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de eletrofisiologia cardíaca"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de testes cardíacos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de ecocardiografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de testes ECG"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de testes extensivos de funções pulmonares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório microvascular"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de leitura de marcapasso ou icd"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de marca-passo ou monitor hotter"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de visualização de procedimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de testes de funções pulmonares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de esteira de funções pulmonares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de triagem pulmonar"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Cubículo de inalação respiratória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de limpeza de equipamentos de terapia respiratória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de testes espirométricos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de ecocardiografia por estresse"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de esteira de testes por estresse"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.22.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de ecocardiograma transesofágico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de procedimentos diagnósticos e tratamento geral"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de preparação de alérgeno"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.01.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de injeção alérgica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.01.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço para testes de alergia cutâneos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de testes pré-parto (nst)"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Escritório ou controle de tratamento por biofeedback"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento por biofeedback"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de modelagem de talas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento quimioterapêutico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de dermatologia crioterapéutica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos dermatológicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação de equipamentos esterilizados de diálise"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Processamento de equipamentos contaminados de diálise"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de treinamento de diálise"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame eletroencefalográfico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de instrumentos e trabalho eletroencefalográficos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de monitoramento e estudo de sono ou eletroencefalografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de eletromiografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos de otorrinolaringologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de resposta de potenciais evocados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento de uso geral (área contaminada)"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de imunização"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Chuveiro de descontaminação de doenças infecciosas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Quarto de descontaminação de doenças infecciosas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de unidade de apoio a vida"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento obstétrico e ginecológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.70
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de observação e tratamento de pacientes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.73
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento por pentamidina"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.76
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de diálise peritoneal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.79
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos de diálise peritoneal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.82
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento fototerápico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.85
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estação privada de diálise renal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.85.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de diálise renal com pressão negativa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.85.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Cubículo para diálise renal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.85.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento de água"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.88
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de estudos do sono"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.91
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de observação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.94
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento médico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.94.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Cubículo de tratamento médico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.25.97
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de testes neuropsicológicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de medicina dos olhos e ouvidos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de audiologia imitanciométrica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Cabine de exame audiométrico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame audiométrico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala multiexame de audiometria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de audiologia eletrofisiológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de testes de aparelhos auriculares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de eletroretinografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exames de otorrinolaringologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exames ou treinamento - impedimentos de visão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Cadeira oftalmológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento a laser"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos oftalmológicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exames oftalmológicos ou optométricos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de fotografia - oftalmologia ou optometria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento prk ou lasik"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de descanso com eixo de rotação vertical senoidal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de testes com mesa inclinável"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de treinamento - impedimentos de visão - politrauma"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tomografia de ultrassom ou coerência ótica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de vestibulografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de triagem de visão ou audição"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de triagem de visão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estação de testes de visão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.70
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de campos de visão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.73
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de entrega ou prova de lentes de contato"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.28.76
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de entrega ou prova de óculos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de endoscopia ou gastroenterologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação de equipamentos de broncoscopia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos de broncoscopia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de limpeza de endoscópico - esterilização e armazenamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de endoscopia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de gastroenterologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de proctoscopia ou sigmoidoscopia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.31.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento urodinámico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços cirúrgicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Oficina e armazém anestésico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de operações cardíacas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de bomba cardíaca"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de parto cesariana"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cistoscopia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Armazém de equipamentos cirúrgicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de seção congelada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de operações gerais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de indução de bloqueio nervoso"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de operações neurocirúrgicas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de operações ortopédicas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de retenção de pacientes cirúrgicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Baia de recuperação pós-anestésica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de isolamento de recuperação pós-anestésica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Salão de recuperação pós-operatória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de preparação e recuperação cirúrgica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.46.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Baia de preparação e recuperação cirúrgica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.46.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação e recuperação cirúrgica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de operações para pequenos procedimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de paramentação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala subestéril"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de armazenagem estéril da sala de cirurgia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cirurgia com tratamento a laser"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de recuperação cirúrgica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.34.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de trabalho e apoio da sala cirúrgica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de laboratórios clínicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório clínico automatizado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de bioensaio (radioimunoensaio)"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de gases do sangue"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de hemoterapia do sangue"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de dissecção de ossos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de química clínica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de microbiologia clínica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de citologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de triagem e histologia citolófica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de dermatologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Suíte de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de sistema de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de entomologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de citometria de fluxo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de microscópio de fluorescência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de laboratório clínico geral"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de hematologia ou coagulação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de rotina de hematologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de histologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de imunopatologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de biossegurança microbiológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de microbiologia micológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de microbiologia de micobactérias"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.70
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de biópsias dermatológicas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.73
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de micologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.76
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de estudo de nefrologia renal"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.79
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de estudos renais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.82
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de química especial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.85
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de teste de urina"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.88
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de urinálise"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.91
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de urologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.37.94
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de autópsia médica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de apoio de laboratório clínico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estação de doadores de banco de sangue"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparo de banco de sangue"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de armazenamento de banco de sangue"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de armazenamento e transfusão do banco de sangue"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de coleta de amostras sanguíneas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Banco celular criogênico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de processamento automatizado de dados de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cortes de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala escura de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de desenvolvimento - impressão e ampliação de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de acabamento de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação de microscópio eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de descontaminação e lavagem de vidraria do laboratório clínico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de lavagem de vidraria do laboratório clínico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de armazenamento de lâminas e blocos do laboratório clínico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação de soluções e esterilização do laboratório clinico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de armazenamento de tecidos do laboratório clínico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de preparação de mídia microbiológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de inventário - processamento e distribuição de amostras"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.40.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de tratamento de água"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços farmacêuticos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de preparação de quimioterápicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de preparação de componente estéril - alto risco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de preparação de componente estéril - baixo risco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de componentes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação de dialisato"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Antecâmara de mistura intravenosa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de mistura intravenosa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação de medicações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estação de distribuição de metadona"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de preparação de remédios oncológicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de atendimento da farmácia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de distribuição da farmácia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de produção e pré-embalagem de medicamentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estação de recebimento de prescrições"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala segura de verificação e armazenamento de medicamentos controlados da farmácia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.43.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de descarte seguro de substâncias controladas da farmácia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de logística de serviços médicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de lavagem automatizada de carrinhos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de autoclave de doenças infecciosas bsl3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de autoclave suíte bsl3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de montagem de carrinhos hospitalares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de retenção de carrinhos hospitalares limpos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de reabastecimento de carrinhos com material médico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de armazenamento e preparo de roupa limpa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de montagem e preparação de suprimentos limpos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de preparação de suprimentos limpos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de armazenamento e processamento de equipamentos limpos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de esterilizador por gás óxido de etileno"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de esterilização de instrumentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Central estéril de recebimento e descontaminação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de lavagem manual de carrinhos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de retenção de carrinhos sujos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de recebimento de carrinhos sujos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de recebimento e descontaminação de instrumentos e equipamentos sujos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área hospitalar de montagem e preparação de suprimentos estéreis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.46.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Reparo de eletrônicos biomédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de reabilitação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de treinamento de amputados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Oficina de moldagem de próteses"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de ajustes ou modificações de próteses"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de oficina de soldagem de próteses"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de atividades de informática da reabilitação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de manufatura e desenho de próteses da reabilitação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de alinhamento dinâmico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de exercícios terapêuticos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.22.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de exercícios terapêuticos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.22.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Ginásio de exercícios ou terapia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.22.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de exercícios terapêuticos individuais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.22.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de tratamento ou exercício"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estúdio de provas de próteses oculares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estúdio de provas de próteses faciais ou corporais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Provador da fabricação personalizada de aparelhos ortopédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Provador da fabricação de aparelhos ortopédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Pista de andador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Pista de estudos de andador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de fabricação e modificação de aparelhos auriculares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de hidroterapia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.46.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Tanque hubbard - imersão total"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.46.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Tanque hubbard - imersão parcial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.46.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Piscina terapêutica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.46.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Hidromassagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de reabilitação neurofisiológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de terapia ocupacional"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de treinamento de habilidades cotidianas e avaliação da terapia ocupacional"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de terapia de desenvolvimento pediátrico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de fisioterapia ou terapia cinesiológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exame de posturografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Câmara de pó para fabricação de aparelhos ortopédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.70
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Câmara de fumaça para fabricação de aparelhos ortopédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.73
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Estação de trabalho de aparelhos ortopédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.76
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de apoio para manutenção de aparelhos ortopédicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.79
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Ginásio de terapias de reabilitação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.82
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de terapia individual fonoaudiológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.85
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaço de exame e tratamento fonoaudiológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.88
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Oficina de reparo de cadeira de rodas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.49.91
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Unidade de reabilitação e treinamento de reintegração social"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços odontológicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de esterilização odontológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de operações e higiene odontológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de higiene odontológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de porcelana odontológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de próteses odontológicas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de triagem odontológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de autopreparação odontológica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Minilaboratório de tratamento odontológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento odontológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de pré-anestesia para tratamento odontológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento endoffintico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento ortodõntico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento odontológico pediátrico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento periodõntico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento para prótese dentária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de raio x odontológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.49
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparação e esterilização de instrumentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório maxilofacial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de tratamento maxilofacial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de patologia oral"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de residência de cirurgia oral"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cirurgia oral"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de raio x panorâmico odontológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.52.70
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de apoio de raio x odontológico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços de pesquisa e desenvolvimento médico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de pesquisa de recuperação de animais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Barreira biológica do laboratório de procedimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cultura de tecidos de pesquisa biomédica de biossegurança nível 3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cultura de tecidos de pesquisa biomédica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de pesquisa bioquímica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de biossegurança nível 3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de procedimentos de doenças infecciosas de biossegurança nivel 3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos de biossegurança nível 3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de procedimentos de doenças infecciosas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de quarentena de animais de pesquisa de doenças infecciosas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de radiografia de pesquisa veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Oficina de máquinas de pesquisa e desenvolvimento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.37
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos radiográficos de pesquisa veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.40
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de diagnósticos de pesquisa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.43
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de pesquisas de ressonância nuclear magnética"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.46
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Laboratório de procedimentos de pesquisa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.37.yy
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala cirúrgica de pesquisa veterinária - sala de preparação de animais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.52
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de quarentena para pesquisa veterinária de doenças infecciosas de biossegurança nível 3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.55
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de triagem para quarentena para pesquisa veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de quarentena para pesquisa veterinária químicas ou radioisótopos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.61
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de quarentena ambiental para pesquisa veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.64
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de quarentena de pesquisa veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.55.67
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cirurgia de pesquisa veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Espaços veterinários"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.01
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Canil de hospitalização"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.04
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de quarentena de animais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.07
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de controle de radiografia veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.10
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de procedimentos de radiografia veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.13
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparo de animais para cirurgia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.16
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de quarentena veterinária de doenças infecciosas biossegurança nível 3"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.19
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Área de triagem de quarentena veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.22
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de exames e tratamento veterinário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.25
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de quarentena veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.28
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de cirurgia veterinária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.31
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de lavagem de gaiolas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.43.58.34
        classe: NBR.A.Ambiente.Hospitalar
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Hospitalar"
          descrição: "Sala de preparo de alimentos veterinários"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Espaços laboratoriais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.01
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de química"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.04
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de biociências"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.07
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de física"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.07.01
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratório de física óptica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.07.04
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratório de pesquisa física"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.10
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de astronomia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.10.01
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratório de pesquisa astronômica"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.13
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de ciências da terra e meio ambiente"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.13.01
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratório de geologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.13.04
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratório de pesquisa de ciências da terra"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.16
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de perícia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.19
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de psicologia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.22
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de testes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.25
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de semicondutores"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.28
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de montagem e testes de componentes mecânicos ou eletrônicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.31
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Laboratórios de testes de materiais e processos que utilizam líquidos ou gases"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.34
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Espaços de armazenamento laboratorial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.46.37
        classe: NBR.A.Ambiente.Laboratorial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Laboratoriais"
          descrição: "Espaços de apoio laboratorial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços comerciais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de escritório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Escritório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Serviços de escritório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Estação de trabalho"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.07.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Estação de trabalho fechada dedicada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.07.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Estação de trabalho fechada compartilhada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.07.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Estação de trabalho dedicada aberta"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.07.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Estação de trabalho compartilhada aberta"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço flexível para trabalho colaborativo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.13
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Arquivo geral e armazenagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.16
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Arquivo e estação de trabalho compartilhada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.19
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Estação de equipamentos compartilhados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.22
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Coworkíng"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.28
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Baia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.01.31
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Balcão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços bancários"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.04.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Área de caixa de banco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.04.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Área de caixa eletrônico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.04.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Área do cofre"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de negócios"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.07.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Pregão"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de demonstração"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.10.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Showroom"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de vendas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço de caixa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço de exibição"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Provador"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Área de máquina de venda automática"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.13
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de leilões"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.16
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço para loja de animais de estimação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.13.19
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Centro comercial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.16
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de serviços e reparos comerciais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.19
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de apoio comercial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.22
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de serviços de hotelaria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.22.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Dormitório"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.22.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Quarto de flat"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Área de apoio a atividades comerciais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Balcão de informações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço de não circulação do hall"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço de correios"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de distribuição de correspondências"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.13
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço de apoio empresarial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.16
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Recepção comercial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.19
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Área de espera comercial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.19.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de espera"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.25.19.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço para filas de espera"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.28
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços de reuniões"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.28.01
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de conferência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.28.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de imprensa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.28.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala comunitária"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.28.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de crises"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.28.13
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Sala de equipamentos para reuniões"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.31
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaços alternativos para trabalho"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.31.04
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Escritório residencial"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.31.07
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Escritório virtual"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.31.10
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço de trabalho flexível"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.49.31.13
        classe: NBR.A.Ambiente.Comercial
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Comerciais"
          descrição: "Espaço para fornecedores"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaços de serviço"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Serviços de bem-estar e cuidados pessoais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01.01
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de maquiagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01.04
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de cabeleireiro"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01.07
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de manicure e pedicure"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01.10
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de massagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01.13
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de limpeza de pele"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.01.16
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de spa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.04
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Serviços de preparação de alimentos e cozinha"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.04.01
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Área de preparação de alimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.04.01.01
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de cocção de alimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.04.01.04
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Estação de lavagem de louças"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaços para alimentação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.01
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Salão de banquetes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.04
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Praça de alimentação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.10
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de buffet"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.13
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de frios e saladas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.16
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço para o balcão de bares"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.19
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Estação de bebidas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.22
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Estação de recebimento de utensílios usados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.25
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Estação de montagem final de pratos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.28
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de venda de produtos perecíveis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.31
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de máquinas automáticas de venda"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.34
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço de retorno de bandejas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.37
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Estação de descarte de alimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.07.40
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Estação de café"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.10
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Serviços de cuidados infantis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.10.01
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Sala de crianças enfermas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.10.07
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço da brinquedoteca"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.10.13
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaço do berçário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.10.16
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Fraldário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.10.19
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Sala de amamentação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.13
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Espaços de lavanderia ou lavagem a seco"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.52.16.16
        classe: NBR.A.Ambiente.Serviço
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Serviços"
          descrição: "Áreas para fumantes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços para produção - fabricação e manutenção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.01
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Áreas de manuseio de materiais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.04
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços de dosagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.07
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços para processo de produção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.07.01
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Bancada de produção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.07.04
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaço de modelagem de produtos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.10
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços de impressão e reprografia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.13
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços controle de qualidade e testes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.13.01
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaço de inspeção de produtos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.13.04
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaço de observação da produção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.16
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços de serviços e reparos da produção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.19
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços de matérias-primas utilizadas no processo de produção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.22
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços de apoio à produção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.55.25
        classe: NBR.A.Ambiente.Fab
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Fabricação e manutenção"
          descrição: "Espaços de estufa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Espaços para contenção e proteção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.01
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Espaços de proteção de animais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.01.01
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Jaula"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.01.04
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Tenda de animais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.01.07
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Canil"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.01.10
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Aquário"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.04
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Espaços de detenção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.04.01
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Cela de detenção"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.04.04
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Cela de detenção provisória"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.04.07
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Pátio de veículos apreendidos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.04.10
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Espaço de convivência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.07
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Espaços para proteção contra intempéries"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.07.01
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Tenda"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.07.04
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Sala blindada contra radiação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.07.07
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Sala blindada contra riscos biológicos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.10
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Espaços para proteção contra a violência"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.10.01
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Quarto do pânico"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.10.04
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Bunker"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.58.10.07
        classe: NBR.A.Ambiente.Contenção
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Contenção e proteção"
          descrição: "Abrigo antibombas"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaços para depósitos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaços de armazenamento de mercadorias"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.01.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço de armazenamento de mercadorias"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.01.04
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço de apoio do depósito de mercadorias"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço de depósitos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Sala de depósito"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.01.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósito geral"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.04
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Vestíbulo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.07
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Chapelaria"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.10
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Guarda-volumes"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.13
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Arquivo de documentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.16
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Sala de suprimentos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.19
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Unidade de armazenamento"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.22
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Área de carga e descarga de contêineres"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.25
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósitos individuais para locação"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.28
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósito operacional (diversos)"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.04.31
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósito operacional de materiais perigosos ou inflamáveis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.07
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaços de armazenamento móveis"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.07.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço para compartimentos de carga de veículos terrestres"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.07.04
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço para contélner portátil"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.07.07
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Berço de embarcações"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.10
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaços de armazenamento com ambiente controlado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.10.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Compartimento para refrigerados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.10.04
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Compartimento para congelados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.10.07
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço de armazenamento com umidade controlada"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.10.10
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Compartimento de armazenamento selado a vácuo"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaços de armazenamento especializado"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.01
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósito de materiais esterilizados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.04
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósito de materiais contaminados"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.07
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Sacristia"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.10
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Religiosos"
          descrição: "Sala de paramentação religiosa"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.13
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Depósito de materiais perigosos"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.16
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Espaço para acervo de livros"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.19
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Área para retirada de bagagem"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

    - Indivíduo:
        nome: 4A.61.13.22
        classe: NBR.A.Ambiente.Depósito
        Fatos:
          é.pertencente.a: "4A.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Espaços"
          subtema: "Depósitos"
          descrição: "Sala segura de evidências criminais"
          categoria.revit: "[  OST_Areas : OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "[ nome-tag-usado ]"
          classe.ifc: "[ IfcZone : IfcSpace : IfcOccupant ]"

---
