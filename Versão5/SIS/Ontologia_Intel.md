---
type: Intel
título: Arquivo de consulta do tema Intel
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:14:46
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:04:07"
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

    - Classe: Cola.Espuma
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir espumas."
        es: "Material de construcción utilizado para adherir espumas."
        en: "Construction material used to adhere foams."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Louça
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir louças."
        es: "Material de construcción utilizado para adherir la vajilla."
        en: "Construction material used to adhere crockery."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Madeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir madeiras."
        es: "Material de construcción utilizado para adherir madera."
        en: "Construction material used to adhere wood."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Metal
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir metais."
        es: "Material de construcción utilizado para adherir metales."
        en: "Construction material used to adhere metals."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Textil
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir texteis."
        es: "Material de construcción utilizado para unir textiles."
        en: "Construction material used to bond textiles."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Defloculante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Aditivos
      Definição:
        pt: "Usado para melhorar a trabalhabilidade do material."
        es: "Se usa para mejorar la manifiabilidad del material."
        en: "Used to improve the workability of the material."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Pigmento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Aditivos
      Definição:
        pt: "Usado para alterar as propriedades cromáticas."
        es: "Se usaba para cambiar propiedades cromáticas."
        en: "Used to change chromatic properties."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Baritada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para proteger da emissão de radiação em salas radiológicas de ambientes hospitalares (salas de radioterapia, radiologia, medicina nuclear de centros de saúde)."
        es: "Material de construcción utilizado para proteger contra la emisión de radiación en salas radiológicas en entornos hospitalarios (radioterapia, radiología, salas de medicina nuclear de centros de salud)."
        en: "Construction material used to protect from radiation emission in radiological rooms in hospital environments (radiotherapy, radiology, nuclear medicine rooms of health centers)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Colante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para colar peças cerámicas ou porcelanatos em paredes ou pisos."
        es: "Material de construcción utilizado para pegar azulejos cerámicos o de porcelana a paredes o suelos."
        en: "Construction material used to glue ceramic or porcelain tiles to walls or floors."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Isolante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para as camadas com isolamento polimérico."
        es: "Material de construcción utilizado para las capas con aislamiento polimérico."
        en: "Construction material used for the layers with polymeric insulation."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Lastro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para a formação de contrapisos ou camadas de lastro em pisos ou nas vias de tránsito e tráfego."
        es: "Material de construcción utilizado para la formación de subsuelos o capas de lastre en suelos o en tráfico y rutas de tráfico."
        en: "Construction material used for the formation of subfloors or ballast layers on floors or on traffic and traffic routes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Reguladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para regularizar e acabar as alvenarias. Incluem os chapiscos, emboços e rebocos."
        es: "Material de construcción utilizado para regularizar y acabar la mampostería. Incluyen fundiciones en bruto, yesos y yesos."
        en: "Construction material used to regularize and finish the masonry. They include roughcasts, plasters and plasters."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C10
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Reguladores
      Definição:
        pt: "Material construtivo usado como concreto magro para lastro de regularização não estrutural."
        es: "Material de construcción utilizado como hormigón pobre para lastre de regularización no estructural."
        en: "Construction material used as lean concrete for non-structural regularization ballast."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C15
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Reguladores
      Definição:
        pt: "Material construtivo usado como concreto de contrapiso, enchimento, calçadas não permitido em armado estrutural."
        es: "Material de construcción utilizado como hormigón de contrapiso, relleno y aceras sin resistencia para refuerzo estructural."
        en: "Construction material used as subfloor concrete, filling, sidewalks not allowed in structural reinforcement."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C20
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto mínimo para concreto armado em ambientes pouco agressivos."
        es: "Material de construcción utilizado como hormigón armado mínimo en entornos de baja agresividad."
        en: "Construction material used as minimum concrete for reinforced concrete in low aggressive environments."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C25
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto estrutural em obras correntes: sapatas, vigas, pilares, lajes"
        es: "Material de construcción utilizado como hormigón estructural en obras de: zapatas, vigas, columnas, losas."
        en: "Construction material used as structural concrete in current works: footings, beams, columns, slabs"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C30
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de ambientes urbanos agressivos, pisos industriais, cargas elevadas."
        es: "Material de construcción utilizado como hormigón para entornos urbanos agresivos, suelos industriales, cargas elevadas."
        en: "Construction material used as concrete for aggressive urban environments, industrial floors, high loads."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C35
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de estruturas solicitadas, pré-moldados, elementos esbeltos."
        es: "Material de construcción utilizado como hormigón para estructuras solicitadas, elementos prefabricados, delgados."
        en: "Construction material used as concrete for requested structures, precast, slender elements."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C40
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de ambientes marinhos/industriais agressivos, edifícios altos."
        es: "Material de construcción utilizado como hormigón para entornos marinos/industriales hostiles, edificios altos."
        en: "Construction material used as concrete for harsh marine/industrial environments, tall buildings."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C45
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de protendidos e pré-moldados de maior desempenho."
        es: "Material de construcción utilizado como hormigón pretenado y prefabricado con mayor rendimiento."
        en: "Construction material used as prestressed and precast concrete with higher performance."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C50
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de protendidos e obras especiais."
        es: "Material de construcción utilizado como hormigón pretensado y obras especiales."
        en: "Construction material used as prestressed concrete and special works."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C55
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de concretos de alto desempenho (pontes, túneis e Obras de Arte Especial OAE)."
        es: "Material de construcción utilizado como hormigón para hormigones de alto rendimiento (puentes, túneles y obras especiales de arte de la OAE)."
        en: "Construction material used as concrete for high-performance concretes (bridges, tunnels and OAE Special Works of Art)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C100
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de concretos de alto desempenho (pontes, túneis e Obras de Arte Especial OAE)."
        es: "Material de construcción utilizado como hormigón para hormigones de alto rendimiento (puentes, túneles y obras especiales de arte de la OAE)."
        en: "Construction material used as concrete for high-performance concretes (bridges, tunnels and OAE Special Works of Art)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Tubo.de.Concreto.Armado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para conduzir água de drenagem pluvial, sob vias públicas e grandes aterros"
        es: "Material de construcción utilizado para conducir el drenaje de aguas pluviales bajo carreteras públicas y grandes terraplenes"
        en: "Construction material used to conduct rainwater drainage, under public roads and large embankments"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Concreto.Simples
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para conduzir água de drenagem pluvial superficial e galerias leves."
        es: "Material de construcción utilizado para realizar el drenaje superficial de aguas pluviales y las galerías de iluminación."
        en: "Construction material used to conduct surface rainwater drainage and light galleries."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Concreto.Perfurado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para conduzir água de drenagem, com aberturas ao longo da peça."
        es: "Material de construcción utilizado para conducir el agua de drenaje, con aberturas a lo largo de la pieza."
        en: "Construction material used to conduct drainage water, with openings along the piece."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Concreto.Cravação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para instalação subterrânea por método não destrutivo."
        es: "Material de construcción utilizado para la instalación subterránea mediante métodos no destructivos."
        en: "Construction material used for underground installation by non-destructive method."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.Expandida
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para tampar as frestas ou cobrir em tubulações pré-isoladas e impedir a troca de calor."
        es: "Material de construcción utilizado para tapar huecos o cubrir tuberías preaisladas y evitar el intercambio de calor."
        en: "Construction material used to plug gaps or cover in pre-insulated pipes and prevent heat exchange."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.MPU
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para fazer placas rígidas pré-fabricadas e montadas para formar os dutos de AVAC. Substituem o duto metálico tradicional, agregando isolamento térmico no próprio painel e reduzindo o peso estrutural."
        es: "Material de construcción utilizado para fabricar placas rígidas prefabricadas y ensambladas para formar conductos HVAC. Sustituyen al conducto metálico tradicional, añadiendo aislamiento térmico al propio panel y reduciendo el peso estructural."
        en: "Construction material used to make prefabricated and assembled rigid plates to form HVAC ducts. They replace the traditional metal duct, adding thermal insulation to the panel itself and reducing structural weight."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.PIR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para fazer placas rígidas por poliisocianurato revestidas por lâminas de alumínio em ambas as faces. Para fechamentos como paredes e coberturas."
        es: "Material de construcción utilizado para fabricar placas rígidas de poliisocianurato recubiertas con láminas de aluminio en ambos lados. Para recintos como paredes y tejados."
        en: "Construction material used to make rigid polyisocyanurate plates coated with aluminum sheets on both sides. For enclosures such as walls and roofs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.PUR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para fazer placas rígidas por poliuretano revestidas por lâminas de alumínio em ambas as faces. Para fechamentos como paredes e coberturas."
        es: "Material de construcción utilizado para fabricar placas rígidas de poliuretano recubiertas con láminas de aluminio en ambos lados. Para cierres como paredes y tejados."
        en: "Construction material used to make rigid polyurethane plates coated with aluminum sheets on both sides. For closures such as walls and roofs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Lã.de.Rocha 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para fazer mantas rígidas ou flexíveis aplicadas ao redor de dutos metálicos ou tubulações de grande porte para isolamento térmico e acústico, resistência ao fogo."
        es: "Material de construcción utilizado para fabricar mantas rígidas o flexibles que se aplican alrededor de conductos metálicos o tuberías grandes para aislamiento térmico y acústico, resistencia al fuego."
        en: "Construction material used to make rigid or flexible blankets applied around metal ducts or large pipes for thermal and acoustic insulation, fire resistance."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Lã.de.Vidro 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para cobrir serpentinas de alumínio com lã de vidro e filme plástico externo. Utilizadas nas conexões finais entre os dutos rígidos e os difusores de ar."
        es: "Material de construcción utilizado para cubrir bobinas de aluminio con lana de vidrio y película plástica externa. Utilizado en las conexiones finales entre conductos rígidos y difusores de aire."
        en: "Construction material used to cover aluminum coils with glass wool and external plastic film. Used in the final connections between rigid ducts and air diffusers."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Borracha.Antivibratória
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para absorver vibrações dos compressores e ventiladores. Colocado em cantoneiras, tirantes e suportes de fixação impedindo a transmissão de ruído para a estrutura do edifício."
        es: "Material de construcción utilizado para absorber las vibraciones de compresores y ventiladores. Se colocan en ángulos, barras de dirección y soportes de fijación para evitar la transmisión de ruido a la estructura del edificio."
        en: "Construction material used to absorb vibrations from compressors and fans. Placed on angles, tie rods and fixing brackets preventing the transmission of noise to the building structure."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Borracha.Elastomérica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para isolar tubulações de refrigerante e água gelada. Material de estrutura celular fechada flexível. Evita a condensação superficial e a perda de eficiência."
        es: "Material de construcción utilizado para aislar tuberías de refrigerante y agua fría. Material flexible de estructura de celda cerrada. Evita la condensación superficial y la pérdida de eficiencia."
        en: "Construction material used to insulate refrigerant and chilled water pipes. Flexible closed cell structure material. Avoids surface condensation and loss of efficiency."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Aço.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Ligas.Estruturais
      Definição:
        pt: "Material construtivo usado para a estrutura são ligas de aços estruturais."
        es: "Material de construcción utilizado para la estructura. Son aleaciones de aceros estructurales."
        en: "Construction material used for the structure are structural steel alloys."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember : IfcElementAssembly : IfcMechanicalFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Alumínio.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Ligas.Estruturais
      Definição:
        pt: "Material construtivo usado para a estrutura são ligas de alumínios estruturais."
        es: "Material de construcción utilizado para la estructura. Son aleaciones de aluminios estructurales."
        en: "Construction material used for the structure are structural aluminum alloys."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember : IfcElementAssembly : IfcMechanicalFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Caixa.Metálica.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Metálicas
      Definição:
        pt: "Material construtivo usado para terminais metálicos ou caixas metálicas de distribuição de elétrica."
        es: "Material de construcción utilizado para terminales metálicos o cajas metálicas de distribución eléctrica."
        en: "Construction material used for metal terminals or metal electrical distribution boxes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Caixa.Metálica.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Metálicas
      Definição:
        pt: "Material construtivo usado para terminais metálicos ou caixas metálicas de distribuição de redes de dados e telecomunicações."
        es: "Material de construcción utilizado para terminales metálicos o cajas metálicas para la distribución de redes de datos y telecomunicaciones."
        en: "Construction material used for metal terminals or metal boxes for distribution of data and telecommunications networks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Caixa.PVC.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Plásticas
      Definição:
        pt: "Material construtivo usado para terminais plásticos ou caixas de plásticos de distribuição de elétrica."
        es: "Material de construcción utilizado para terminales de plástico o cajas de distribución eléctrica de plástico."
        en: "Construction material used for plastic terminals or plastic electrical distribution boxes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Caixa.PVC.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Plásticas
      Definição:
        pt: "Material construtivo usado para terminais plásticos ou caixas de plásticos de distribuição de redes de dados e telecomunicações."
        es: "Material de construcción utilizado para terminales o cajas de plástico para la distribución de redes de datos y telecomunicaciones."
        en: "Construction material used for plastic terminals or plastic boxes for distribution of data and telecommunications networks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação dentro de calhas de calhas de elétrica."
        es: "Material de construcción utilizado para conducir el cableado dentro de canalones eléctricos."
        en: "Construction material used to conduct wiring inside electrical gutters."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação dentro de calhas de rede de dados e telecomunicações."
        es: "Material de construcción utilizado para realizar cableado dentro de las vías de la red de datos y telecomunicaciones."
        en: "Construction material used to conduct wiring within data and telecommunications network rails."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.de.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para coletar de água de telhados."
        es: "Material de construcción para colectar agua pluvial en tejados."
        en: "Construction material for collecting rainwater on roofs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork : OST_Roofs ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting : IfcRoof]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.Leito.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação de elétrica."
        es: "Material de construcción utilizado para conducir el cableado eléctrico."
        en: "Construction material used to conduct electrical wiring."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.Leito.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação das redes de dados e telecomunicações."
        es: "Material de construcción utilizado para realizar el cableado de redes de datos y telecomunicaciones."
        en: "Construction material used to conduct the wiring of data and telecommunications networks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Canaleta.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Plásticas
      Definição:
        pt: "Material construtivo usado para conduzir canaletas de elétrica."
        es: "Material de construcción utilizado para accionar canales eléctricos."
        en: "Construction material used to drive electric channels."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Canaleta.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Plásticas
      Definição:
        pt: "Material construtivo usado para conduzir canaletas de rede de dados e telecomunicações."
        es: "Material de construcción utilizado para realizar canales de datos y redes de telecomunicaciones."
        en: "Construction material used to conduct data and telecommunications network channels."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Canaleta.de.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Plásticas
      Definição:
        pt: "Material construtivo usado para coletar de água de telhados."
        es: "Material de construcción para colectar agua pluvial en tejados."
        en: "Construction material for collecting rainwater on roofs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork : OST_Roofs ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting : IfcRoof]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Flex.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Flex
      Definição:
        pt: "Material construtivo usado para conduzir a fiação elétrica em eletrodutos flexíveis."
        es: "Material de construcción utilizado para conducir el cableado eléctrico en conductos flexibles."
        en: "Construction material used to conduct electrical wiring in flexible conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentFLEXIBLESEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Flex.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Flex
      Definição:
        pt: "Material construtivo usado para conduzir a fiação da rede de dados e telecomunicações em condutos flexíveis."
        es: "Material de construcción utilizado para conducir el cableado de la red de datos y telecomunicaciones en conductos flexibles."
        en: "Construction material used to conduct the wiring of the data and telecommunications network in flexible conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentFLEXIBLESEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Rígido.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Rígidos
      Definição:
        pt: "Material construtivo usado para conduzir a fiação elétrica em eletrodutos rígidos."
        es: "Material de construcción utilizado para conducir el cableado eléctrico en conductos rígidos."
        en: "Construction material used to conduct electrical wiring in rigid conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Rígido.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Rígidos
      Definição:
        pt: "Material construtivo usado para conduzir a fiação de rede de dados e telecomunicações em condutos rígidos."
        es: "Material de construcción utilizado para realizar el cableado de redes de datos y telecomunicaciones en conductos rígidos."
        en: "Construction material used to conduct data and telecommunications network wiring in rigid conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Fiação.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Fiações.Metálicas
      Definição:
        pt: "Material construtivo usado para a fiação nos cabos de elétrica."
        es: "Material de construcción utilizado para cablear cables eléctricos."
        en: "Construction material used for wiring in electrical cables."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_WireMaterials ]"
        classe.ifc: "[ IfcMaterial ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Fiação.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Fiações.Metálicas
      Definição:
        pt: "Material construtivo usado para a fiação nos cabos de rede de dados e telecomunicações."
        es: "Material de construcción utilizado para cablear cables de redes de datos y telecomunicaciones."
        en: "Construction material used for wiring in data network and telecommunications cables."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_WireMaterials ]"
        classe.ifc: "[ IfcMaterial ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Grelha.Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Peças.Metálicas
      Definição:
        pt: "Material construtivo usado para fazer grelhas."
        es: "Material de construcción utilizado para fabricar rejillas."
        en: "Construction material used to make grilles."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Difusor.Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Peças.Metálicas
      Definição:
        pt: "Material construtivo usado para fazer difusores de ar."
        es: "Material de construcción utilizado para fabricar difusores de aire."
        en: "Construction material used to make ar diffusers."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Quadro.Metálico.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Metálicos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição metálicos para elétrica."
        es: "Material de construcción utilizado para pasadizos metálicos a eléctricos o tableros de distribución."
        en: "Construction material used for metallic to electrical passage or distribution boards."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Quadro.Metálico.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Metálicos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição metálicos para rede de dados e telecomunicações."
        es: "Material de construcción utilizado para pasos metálicos o paneles de distribución para redes de datos y telecomunicaciones."
        en: "Construction material used for metal passage or distribution boards for data and telecommunications network."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Quadro.PVC.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Plásticos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição em PVC para elétrica."
        es: "Material de construcción utilizado para pasajes de PVC o paneles de distribución para electricidad."
        en: "Construction material used for PVC passage or distribution boards for electrical."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Quadro.PVC.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Plásticos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição em PVC para rede de dados e telecomunicações."
        es: "Material de construcción utilizado para pasaportes de PVC o placas de distribución para redes de datos y telecomunicaciones."
        en: "Construction material used for PVC passage or distribution boards for data and telecommunications network."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Vedante.Mastique
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Vedantes
      Definição:
        pt: "Material construtivo usado para selar e ser flexível, resistente a temperatura e umidade. Aplicados em junção de dutos e passagens de tubulações para evitar vazamentos de ar."
        es: "Material de construcción utilizado para sellar y ser flexible, resistente a la temperatura y la humedad. Se aplica en la unión de conductos y conductos de tubería para evitar fugas de aire."
        en: "Construction material used to seal and be flexible, resistant to temperature and humidity. Applied at the junction of ducts and pipe passages to prevent air leaks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Vedante.Plástico.ABS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Vedantes
      Definição:
        pt: "Material construtivo usado para fabricar grelhas, difusores e tomadas de ar externo pela durabilidade e facilidade de acabamento."
        es: "Material de construcción utilizado para fabricar rejillas, difusores y tomas de aire externas debido a su durabilidad y facilidad de acabado."
        en: "Construction material used to manufacture grilles, diffusers and external air intakes due to its durability and ease of finishing."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Vedante.de.Silicone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Vedantes
      Definição:
        pt: "Material construtivo usado para selar e ser flexível, resistente a temperatura e umidade. Aplicados em junção de dutos e passagens de tubulações para evitar vazamentos de ar."
        es: "Material de construcción utilizado para sellar y ser flexible, resistente a la temperatura y la humedad. Se aplica en la unión de conductos y conductos de tubería para evitar fugas de aire."
        en: "Construction material used to seal and be flexible, resistant to temperature and humidity. Applied at the junction of ducts and pipe passages to prevent air leaks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Aço.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para conduzir água gelada e água de condensação em diâmetros maiores, devido ao baixo custo em larga escala e alta resistência mecânica em sistemas de AVAC centralizados e chillers."
        es: "Material de construcción utilizado para conducir agua fría y agua de condensación en diámetros mayores, debido al bajo coste a gran escala y la alta resistencia mecánica en sistemas centralizados de climatización y enfriadores."
        en: "Construction material used to conduct chilled water and condensation water in larger diameters, due to the low large-scale cost and high mechanical strength in centralized HVAC systems and chillers."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Aço.Costura
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para canalizações de aço com costura (especificações NBR 5580 ou NBR 5590)."
        es: "Material de construcción utilizado para tuberías de acero soldadas (especificaciones NBR 5580 o NBR 5590)."
        en: "Construction material used for welded steel pipes (NBR 5580 or NBR 5590 specifications)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.01 ]"

    - Classe: Tubo.de.Aço.Galvanizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para fazer as chapas metálicas para fabricar dutos de distribuição de ar. O revestimento de zinco protege o aço contra ferrugem em ambientes internos padrão."
        es: "Material de construcción utilizado para fabricar las chapas metálicas para fabricar conductos de distribución de aire. El recubrimiento de zinc protege el acero del óxido en ambientes interiores estándar."
        en: "Construction material used to make the metal sheets to manufacture air distribution ducts. The zinc coating protects the steel from rust in standard indoor environments."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Aço.Inoxidável
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para as instalações industriais, farmacêuticas ou alimentícias que exigem extrema resistência à corrosão, além de alta higiene e longa durabilidade."
        es: "Material de construcción utilizado en instalaciones industriales, farmacéuticas o alimentarias que requieren una resistencia extrema a la corrosión, así como alta higiene y larga durabilidad."
        en: "Construction material used for industrial, pharmaceutical or food facilities that require extreme resistance to corrosion, as well as high hygiene and long durability."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para proteger os tubos e dutos leves das condições ambientais de maior umidade ou presença de agentes corrosivos (como regiões litorâneas ou laboratórios)."
        es: "Material de construcción utilizado para proteger tuberías y conductos de luz de condiciones ambientales de mayor humedad o de la presencia de agentes corrosivos (como regiones costeras o laboratorios)."
        en: "Construction material used to protect light pipes and ducts from environmental conditions of greater humidity or the presence of corrosive agents (such as coastal regions or laboratories)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Cobre
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para canalizações e redes de água quente ou gás. o cobre também é material de tubulações refrigerantes (linhas de líquido e sucção). Possui excelente condutividade térmica, alta resistência à corrosão interna e boa maleabilidade para dobras e soldagem a prata/foscoper."
        es: "Material de construcción utilizado para fontanería y redes de agua caliente o gas. El cobre también es un material para tuberías refrigerantes (líquidos y tuberías de succión). Tiene una excelente conductividad térmica, alta resistencia a la corrosión interna y buena maleabilidad para doblar y soldar con plata/fósforo."
        en: "Construction material used for plumbing and hot water or gas networks. Copper is also a material for refrigerant pipes (liquid and suction lines). It has excellent thermal conductivity, high resistance to internal corrosion and good malleability for bending and silver/phosphor welding."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05 ]"

    - Classe: Tubo.de.FoFo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para canalizações de saneamento básico de ferro fundido."
        es: "Material de construcción utilizado para tuberías básicas de hierro fundido."
        en: "Construction material used for cast iron basic sanitation pipes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Classe: Tubo.de.Latão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para as redes de água o latão."
        es: "Material de construcción utilizado en redes de agua: latón."
        en: "Construction material used for water networks: brass."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05.01 ]"

    - Classe: Tubo.de.Multicamada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Multicamadas
      Definição:
        pt: "Material construtivo usado para conduzir água. Tubos compostos por uma camada interna de plástico (PEX), uma camada intermediária de alumínio contínuo (Al) e uma camada externa de plástico protetor. Tubo flexível conectado por crimpagem."
        es: "Material de construcción utilizado para conducir agua. Tubos compuestos por una capa interior de plástico (PEX), una capa intermedia de aluminio continuo (Al) y una capa exterior de plástico protector. Tubo flexible conectado mediante crimping."
        en: "Construction material used to conduct water. Tubes composed of an inner layer of plastic (PEX), an intermediate layer of continuous aluminium (Al) and an outer layer of protective plastic. Flexible tube connected by crimping."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.PVC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Plásticos
      Definição:
        pt: "Material construtivo usado para conduzir as redes de agua e esgoto doméstica. PVC (Policloreto de Vinila)."
        es: "Material de construcción utilizado para conducir redes domésticas de agua y alcantarillado. PVC (cloruro de polivinilo)."
        en: "Construction material used to conduct domestic water and sewage networks. PVC (Polyvinyl Chloride)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.16 ]"

    - Classe: Tubo.de.PVCO
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Plásticos
      Definição:
        pt: "Material construtivo usado para conduzir as redes de agua e esgoto doméstica. PVC Orientado (Policloreto de Vinila). Material mais resistente que PVC."
        es: "Material de construcción utilizado para conducir redes de agua y alcantarillado domésticas. PVC orientado (cloruro de polivinilo). Material más resistente que el PVC."
        en: "Construction material used to conduct domestic water and sewage networks. Oriented PVC (Polyvinyl Chloride). Material more resistant than PVC."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.16 ]"

    - Classe: Tubo.de.PEAD
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Termoplásticos
      Definição:
        pt: "Material construtivo usado para conduzir redes de água, gás, saneamento, irrigação. Termofusão PEAD (Polietileno de Alta Densidade) é um polímero termoplástico derivado do petróleo."
        es: "Material de construcción utilizado para conducir agua, gas, saneamiento y redes de riego. La termofusión de HDPE (polietileno de alta densidad) es un polímero termoplástico derivado del petróleo."
        en: "Construction material used to conduct water, gas, sanitation, irrigation networks. HDPE (High Density Polyethylene) thermofusion is a thermoplastic polymer derived from petroleum."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.PEX
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Termoplásticos
      Definição:
        pt: "Material construtivo usado para conduzir água gelada ou quente e em linhas de drenagem de condensado, pois são imunes à corrosão e evitam o incrustamento interno."
        es: "Material de construcción utilizado para conducir agua fría o caliente y en las tuberías de drenaje de condensados, ya que son inmunes a la corrosión y evitan el ensuciamiento interno."
        en: "Construction material used to conduct chilled or hot water and in condensate drainage lines, as they are immune to corrosion and prevent internal fouling."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.PPR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Termoplásticos
      Definição:
        pt: "Material construtivo usado para conduzir água gelada ou quente e em linhas de drenagem de condensado, pois são imunes à corrosão e evitam o incrustamento interno."
        es: "Material de construcción utilizado para conducir agua fría o caliente y en las tuberías de drenaje de condensados, ya que son inmunes a la corrosión y evitan el ensuciamiento interno."
        en: "Construction material used to conduct chilled or hot water and in condensate drainage lines, as they are immune to corrosion and prevent internal fouling."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Catálogo.de.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Catalogados
        Niv4: Catálogos.de.Produtos
      Definição:
        pt: "Catálogo de materiais e produtos construtivos usado para explicar os modelos ou produtos produzidos por um fabricante. Normalmente com dados de propriedades técnicas dos produtos."
        es: "Catálogo de construcción utilizado para explicar los modelos o productos fabricados por un fabricante. Normalmente con datos sobre las propiedades técnicas de los productos."
        en: "Catalog of material used to explain the models or products produced by a manufacturer. Usually with data on the technical properties of the products."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 5I ]"

    - Classe: Catálogo.de.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Catalogados
        Niv4: Catálogos.de.Produtos
      Definição:
        pt: "Catálogo de materiais e produtos construtivos usado para explicar os modelos ou produtos vendidos por um fornecedor. Pode misturar produtos de vários fabricantes e ter finalidade ilustrativa comercial."
        es: "Catálogo de construcción utilizado para explicar los modelos o productos vendidos por un proveedor. Puede mezclar productos de varios fabricantes y tener un propósito ilustrativo comercial."
        en: "Catalog of material used to explain the models or products sold by a supplier. It can mix products from several manufacturers and have a commercial illustrative purpose."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 5I ]"

    - Classe: Catálogo.de.Construtor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Catalogados
        Niv4: Catálogos.de.Produtos
      Definição:
        pt: "Catálogo de materiais e produtos construtivos criado pelo construtor para cadastrar os produtos."
        es: "Catálogo de materiales y productos constructivos creado por el constructor para cadastrar los productos usados en la obra."
        en: "Catalog of construction materials and products prepared by the contractor to record all items used in the construction work."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 5I ]"

    - Classe: Circuito.Luz.Geral
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Sistemas.Elétricos
        Niv4: Sistema.de.Iluminação
      Definição:
        pt: "Sistema Elétrico de Iluminação"
        es: "Sistema Eléctrico de Iluminación"
        en: "Electrical Lighting System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Circuito.Luz.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Sistemas.Elétricos
        Niv4: Sistema.de.Iluminação
      Definição:
        pt: "Sistema Elétrico de Iluminação"
        es: "Sistema Eléctrico de Iluminación"
        en: "Electrical Lighting System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Circuito.Elétrico.Geral
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Sistemas.Elétricos
        Niv4: Sistema.de.Força
      Definição:
        pt: "Sistema Elétrico "
        es: "Sistema Eléctrico "
        en: "Electrical System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Circuito.Elétrico.Força
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Sistemas.Elétricos
        Niv4: Sistema.de.Força
      Definição:
        pt: "Sistema Elétrico de Força"
        es: "Sistema Eléctrico de Fuerza"
        en: "Electric Power System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Circuito.Elétrico.Solar
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Sistemas.Elétricos
        Niv4: Sistema.de.Força
      Definição:
        pt: "Sistema Elétrico de Geração Solar"
        es: "Sistema Eléctrico de Generación Solar"
        en: "Solar Generation Electric System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Acessório.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Acessório.Elétrico
      Definição:
        pt: "Acessório de Elétrica"
        es: "Accesorio de eléctrica"
        en: "Electrical Accessory"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Acessório.Motriz
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Acessório.Elétrico
      Definição:
        pt: "Acessório Mecânico"
        es: "Accesorio mecánico"
        en: "Mechanical Accessory"
      Elementos:
        categoria.revit: "[ MechanicalEquipment ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Aparelho.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Aparelho inespecífico alimentado com energia elétrica."
        es: "Dispositivo no específico alimentado por electricidad."
        en: "Electrical general appliance."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Aquecedor.de.Água
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Aquecedor de água independente."
        es: "Calentador de agua independiente."
        en: "Electrical freestanding water. heater"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFREESTANDINGWATERHEATER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Aquecedor.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Aquecedor elétrico independente."
        es: "Calefactor eléctrico independiente."
        en: "Electrical freestanding heater."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFREESTANDINGELECTRICHEATER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Bebedouro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Bebedouro independente."
        es: "Bebedor independiente."
        en: "Electrical freestanding water. cooler"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFREESTANDINGWATERCOOLER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Forno.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Fogão elétrico."
        es: "Horno eléctrico."
        en: "Electrical cooker."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceELECTRICCOOKER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Forno.Microondas
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Micro‑ondas."
        es: "Horno microondas."
        en: "Electrical microwave."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceMICROWAVE ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Fotocopiadora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Fotocopiadora."
        es: "Fotocopiadora."
        en: "Electrical photocopier."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliancePHOTOCOPIER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Freezer
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Freezer doméstico."
        es: "Congelador doméstico."
        en: "Electrical freezer."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFREEZER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Freezer.Laboratorial
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Freezer especial para pesquisas biológicas usado em salas frias."
        es: "Congelador especial para investigación biológica utilizado en cámaras frías."
        en: "Electrical freezer."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFREEZER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Geladeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Geladeira."
        es: "Heladera."
        en: "Electrical refrigerator."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceREFRIGERATOR ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Geladeira.Freezer
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Geladeira com freezer."
        es: "Heladera con congelador."
        en: "Electrical fridge_freezer."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFRIDGE_FREEZER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Máquina.Expendedora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Máquina de venda automática."
        es: "Máquina expendedora."
        en: "Electrical vending machine."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceVENDINGMACHINE ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Máquina.Lava.Louça
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Máquina de Lavar Louças."
        es: "Máquina lavavajillas."
        en: "Electrical dish washer."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceDISHWASHER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Máquina.Lava.Roupa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Máquina de Lavar Roupas."
        es: "Máquina lavaropa."
        en: "Electrical washing machine."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceWASHINGMACHINE ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Máquina.Seca.Roupa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Máquina de Secar Roupas."
        es: "Máquina secaropa."
        en: "Electrical tumble dryer."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceTUMBLEDRYER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Processador.Alimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Processador de alimentos / máquina de cozinha."
        es: "Procesador de alimentos de cocina."
        en: "Electrical kitchen machine."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceKITCHENMACHINE ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Secador.de.Mão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Secador de mãos."
        es: "Secador de manos."
        en: "Electrical handdryer."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceHANDDRYER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Televisor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Televisor"
        es: "Televisor."
        en: "Electrical TV.."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceHANDDRYER ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Ventilador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Aparelho.Elétrico
      Definição:
        pt: "Ventilador de teto."
        es: "Ventilador de techo."
        en: "Electrical freestanding fan."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricApplianceFREESTANDINGFAN ]"
      Códigos:
        código.abnt: "[ 3E.56.06 ]"

    - Classe: Banco.de.Capacitores
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Armazena energia elétrica quando uma fonte de alimentação externa."
        es: "Almacena energía eléctrica cuando es una fuente externa de alimentación."
        en: "It stores electrical energy when an external power supply."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceCAPACITORBANK ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Banco.de.Indutores
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Armazena energia elétrica num campo magnético usando a propriedade elétrica de indutância."
        es: "Almacena energía eléctrica en un campo magnético utilizando la propiedad eléctrica de inductancia."
        en: "It stores electrical energy in a magnetic field using the electrical property of inductance."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceINDUCTORBANK ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bateria
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Armazena energia na forma química para que possa ser liberada como energia elétrica."
        es: "Almacena energía en forma química para que pueda liberarse como energía eléctrica."
        en: "It stores energy in chemical form so that it can be released as electrical energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceBATTERY ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Capacitor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Armazena carga elétrica quando uma fonte de alimentação externa está presente."
        es: "Almacena carga eléctrica cuando hay una fuente de alimentación externa."
        en: "It stores electrical charge when an external power supply is present."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceCAPACITOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Compensador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Fixar ou ajustar o parâmetro de energia elétrica, como perda de tensão ou potência."
        es: "Corrija o ajusta el parámetro de potencia eléctrica, como el voltaje o la pérdida de energía."
        en: "Fix or adjust the electrical power parameter, such as voltage or power loss."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceCOMPENSATOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Filtro.Harmônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Injeta constantemente correntes que correspondem precisamente aos componentes harmônicos desenhados."
        es: "Inyecta constantemente corrientes que corresponden exactamente a los componentes armónicos diseñados."
        en: "It constantly injects currents that precisely correspond to the designed harmonic components."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceHARMONICFILTER ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Indutor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Usado em circuitos ou sistemas de potência devido à sua indutância, atuando como um componente de elétrica."
        es: "Utilizado en circuitos o sistemas eléctricos debido a su inductancia, actuando como componente eléctrico."
        en: "Used in circuits or power systems due to its inductance, acting as a component of electrical."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceINDUCTOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Recarga
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Recarregador ou carregador de bateria é um dispositivo usado para colocar energia numa célula secundária ou recarregável."
        es: "Un cargador de baterías es un dispositivo utilizado para suministrar energía a una celda secundaria o recargable."
        en: "A battery charger is a device used to put power into a secondary or rechargeable cell."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceRECHARGER ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: UPS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Bateria.Elétrica
      Definição:
        pt: "Fornece uma fonte alternativa de fonte de alimentação por tempo limitado em caso de falha."
        es: "Proporciona una fuente de alimentación alternativa por un tiempo limitado en caso de fallo."
        en: "Provides an alternative power supply for a limited time in the event of a failure."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceUPS ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Acessório de cabo é uma peça colocada numa junção, transição ou terminação num sistema."
        es: "Un accesorio de cable es una pieza colocada en una unión, transición o terminación en un sistema."
        en: "A cable accessory is a part placed at a junction, transition, or termination in a system."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFitting ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo.Conetor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Acessório que une dois segmentoss de cabo do mesmo tipo de conector (embora potencialmente diferentes."
        es: "Accesorio que une dos segmentos de cable del mismo tipo de conector (aunque potencialmente diferentes."
        en: "Accessory that joins two cable segments of the same connector type (although potentially different."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo.Divisor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Fan out é uma conexão de cabo especial que fornece uma transição segura de unidades de cabo multifibra."
        es: "La salida en abanico es una conexión de cable especial que proporciona una transición segura desde unidades de cable multifibra."
        en: "Fan out is a special cable connection that provides a safe transition from multi-fiber cable units."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFittingFANOUT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo.Entrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Conexão que inicia um segmentos de cabo num elemento não elétrico, como uma braçadeira de aterramento conectada."
        es: "Una conexión que inicia un segmento de cable en un elemento no eléctrico, como una abrazadera de tierra conectada."
        en: "A connection that initiates a cable segment on a non-electrical element, such as a connected ground clamp."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFittingENTRY ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo.Junção
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Acessório que une três ou mais segmentoss de tipos de conectores arbitrários para divisão de sinal."
        es: "Accesorio que une tres o más segmentos de tipos de conectores arbitrarios para la división de señales."
        en: "Accessory that joins three or more segments of arbitrary connector types for signal splitting."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFittingJUNCTION ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo.Saída
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Conexão que termina um segmentos de cabo num elemento não elétrico, como uma braçadeira de aterramento conectada."
        es: "Una conexión que termina un segmento de cable en un elemento no eléctrico, como una abrazadera de tierra conectada."
        en: "A connection that terminates a cable segment in a non-electrical element, such as a connected ground clamp."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFittingEXIT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Cabo.Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Conexão
      Definição:
        pt: "Acessório que une dois segmentoss de cabo de diferentes tipos de conectores."
        es: "Accesorio que une dos segmentos de cable de diferentes tipos de conectores."
        en: "Accessory that joins two cable segments of different types of connectors."
      Elementos:
        categoria.revit: "[ OST_ConduitFitting : OST_ConduitFittingCenterLine ]"
        classe.ifc: "[ IfcCableFittingTRANSITION ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Cabo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Segmento
      Definição:
        pt: "Segmento de fiação para transportar energia elétrica."
        es: "Segmento de cableado para transportar energía eléctrica."
        en: "Segment to carry electrical energy."
      Elementos:
        categoria.revit: "[ OST_Cable : OST_Conduit : OST_ConduitCenterLine : OST_ConduitDrop : OST_ConduitRiseDrop : OST_ConduitRun ]"
        classe.ifc: "[ IfcCableSegment ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Cabo.Fibra
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Segmento
      Definição:
        pt: "Segmento de fibra é uma fibra óptica individual usada em sistemas de telecomunicações para transmitir dados."
        es: "Segmento de fibra es una fibra óptica individual utilizada en sistemas de telecomunicaciones para transmitir datos."
        en: "Segment of fiber is an individual optical fiber used in telecommunications systems to transmit data."
      Elementos:
        categoria.revit: "[ OST_Cable : OST_Conduit : OST_ConduitCenterLine : OST_ConduitDrop : OST_ConduitRiseDrop : OST_ConduitRun ]"
        classe.ifc: "[ IfcCableSegmentFIBERSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Cabo.Óptico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Segmento
      Definição:
        pt: "Segmento de cabo óptico é um segmentos de cabo que contém um número variável de segmentos de fibra."
        es: "Segmento de cable óptico es un segmento de cable que contiene un número variable de segmentos de fibra."
        en: "Segment of optical cable segment is a cable segment that contains a variable number of fiber segments."
      Elementos:
        categoria.revit: "[ OST_Cable : OST_Conduit : OST_ConduitCenterLine : OST_ConduitDrop : OST_ConduitRiseDrop : OST_ConduitRun ]"
        classe.ifc: "[ IfcCableSegmentosPTICALCABLESEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Condutor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Segmento
      Definição:
        pt: "Segmento único dentro de um cabo ou um fio exposto (como para aterramento)."
        es: "Segmento dentro de un cable o un cable expuesto (como para la puesta a tierra)."
        en: "Segment of one cable or an exposed wire (such as for grounding)."
      Elementos:
        categoria.revit: "[ OST_Cable : OST_Conduit : OST_ConduitCenterLine : OST_ConduitDrop : OST_ConduitRiseDrop : OST_ConduitRun ]"
        classe.ifc: "[ IfcCableSegmentCONDUCTORSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Pares.Trançados
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Cabeamento.Segmento
      Definição:
        pt: "Segmento de cabo de pares trançados para transportar sinais digitais de dados."
        es: "Segmento de cable de par trenzado para transportar señales de datos digitales."
        en: "Segment of twisted-pair cable for carrying digital data signals."
      Elementos:
        categoria.revit: "[ OST_Cable : OST_Conduit : OST_ConduitCenterLine : OST_ConduitDrop : OST_ConduitRiseDrop : OST_ConduitRun ]"
        classe.ifc: "[ IfcCableSegmentWIREPAIRSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Caixa.de.Passagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Caixa.Elétrica
      Definição:
        pt: "Caixa de Passagem"
        es: "Caja de pasaje"
        en: "Junction Box"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Caixa.de.Derivação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Caixa.Elétrica
      Definição:
        pt: "Caixa de Derivação"
        es: "Caja de derivación"
        en: "Junction Box"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Caixa.de.Interruptor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Caixa.Elétrica
      Definição:
        pt: "Caixa de Interruptor"
        es: "Caja de interruptores"
        en: "Switch Box"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutlet ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Caixa.de.Tomada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Caixa.Elétrica
      Definição:
        pt: "Caixa de Tomada"
        es: "Caja de Tomacorriente"
        en: "Socket Box"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutlet ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conexão de suporte de cabo é conexão que é colocado na junção ou transição no sistema de suporte de cabo. "
        es: "La conexión de soporte de cable es la conexión que se coloca en la unión o transición en el sistema de soporte de cable."
        en: "Cable holder connection is connection that is placed at the junction or transition in the cable support system."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFitting ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Curva
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Acessório que altera a rota do transportador de cabos."
        es: "Accesorio que cambia la ruta del portador de cable."
        en: "Accessory that changes the route of the cable carrier."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Conector
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conector, normalmente usado para unir duas portas dentro de sistema de distribuição de fluxo."
        es: "Conector, generalmente utilizado para unir dos puertos dentro del sistema de distribución de flujo."
        en: "Connector, usually used to join two ports within flow distribution system."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Cruzeta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conexão no qual dois ramais são retirados da rota principal do transportador de cabos simultaneamente."
        es: "Conexión en la que se retiran simultáneamente dos ramales de la ruta principal del transportador de cable."
        en: "Connection in which two branches are removed from the main route of the cable conveyor simultaneously."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingCROSS ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Junção
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conexão com normalmente mais de duas portas usado para redistribuir o fluxo entre as portas."
        es: "Conexión a normalmente más de dos puertos utilizados para redistribuir el flujo entre puertos."
        en: "Connection to normally more than two ports used to redistribute flow between ports."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingJUNCTION ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Redução
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conexão que altera o tamanho físico da rota principal do transportador de cabo. "
        es: "Conexión que cambia el tamaño físico de la ruta principal del portador de cable."
        en: "Connection that changes the physical size of the cable carrier's main route."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingREDUCER ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Te
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conexão no qual um ramal é retirado da rota principal do transportador de cabo. "
        es: "Conexión en la que se retira un ramal de la ruta principal del portador de cable."
        en: "Connection in which a branch is removed from the main route of the cable carrier."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingTEE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Conexão.de.Conduto.Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Conexão
      Definição:
        pt: "Conexão com normalmente duas portas com formas ou tamanhos diferentes."
        es: "Conexión normalmente con dos puertos con diferentes formas o tamaños."
        en: "Connection with normally two ports with different shapes or sizes."
      Elementos:
        categoria.revit: "[ OST_CableTrayFitting : OST_CableTrayFittingCenterLine ]"
        classe.ifc: "[ IfcCableCarrierFittingTRANSITION ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Calha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Segmentos de portador de cabo é um segmentos de fluxo usado especificamente para transportar e suportar cabeamento."
        es: "Los segmentos de portadores de cable son un segmento de flujo que se utiliza específicamente para transportar y soportar el cableado."
        en: "Cable carrier segments is a flow segment used specifically to carry and support cabling."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegment ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Suporte de cabo é um suporte de cabo horizontal fixado em apenas uma extremidade, espaçado em intervalos."
        es: "El soporte de cable es un soporte de cable horizontal fijado en un solo extremo, espaciado a intervalos."
        en: "Cable holder is a horizontal cable holder fixed at only one end, spaced at intervals."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentCABLEBRACKET ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Leito.de.Cabos
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Segmentos de portador aberto no qual os cabos são transportados numa estrutura de escada."
        es: "Segmentos de soporte abiertos en los que los cables se transportan en una estructura de escalera."
        en: "Open carrier segments in which cables are transported on a ladder structure."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentCABLELADDERSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Bandeja.de.Cabos
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Segmentos de portadora (normalmente) aberto no qual os cabos são colocados."
        es: "Segmentos portadores (generalmente) abiertos en los que se colocan los cables."
        en: "Carrier segments (usually) open in which cables are placed."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentCABLETRAYSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.EletroCalha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Segmentos portador fechado com um ou mais compartimentos nos quais os cabos são colocados."
        es: "Segmentos de portadora cerrados con uno o más compartimentos en los que se colocan los cables."
        en: "Closed carrier segments with one or more compartments in which the cables are placed."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentCABLETRUNKINGSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Catenária
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Fio de catenária é um fio longitudinal que suporta os fios de contato ranhurados diretamente ou individualmente."
        es: "El alambre de catenaria es un alambre longitudinal que soporta los alambres de contacto ranurados directa o individualmente."
        en: "Catenary wire is a longitudinal wire that supports the grooved contact wires directly or individually."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentCATENARYWIRE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Conduíte
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Segmentos tubular fechado através do qual os cabos são puxados."
        es: "Segmentos tubulares cerrados a través de los cuales se tiran los cables."
        en: "Enclosed tubular segments through which the cables are pulled."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentCONDUITSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Segmento.de.Descida
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Conduto.Segmento
      Definição:
        pt: "Conta-gotas é um transportador de cabo usado para suspender o cabo de outro cabo. "
        es: "El cuentagotas es un portador de cable que se utiliza para suspender el cable de otro cable."
        en: "Dropper is a cable carrier used to suspend the cable from another cable."
      Elementos:
        categoria.revit: "[ OST_CableTray : OST_CableTrayCenterLine : OST_CableTrayDrop : OST_CableTrayRiseDrop : OST_CableTrayRun ]"
        classe.ifc: "[ IfcCableCarrierSegmentDROPPER ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Filtro.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Filtro.Elétrico
      Definição:
        pt: "Dispositivo elétrico de tratamento de fluxo é usado para remover matéria indesejada de sistema elétrico ou eletrônico."
        es: "El dispositivo de tratamiento de flujo eléctrico se utiliza para eliminar la materia no deseada del sistema eléctrico o electrónico."
        en: "Electrical flow treatment device is used to remove unwanted matter from electrical or electronic system."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcElectricFlowTreatmentDevice ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Filtro.Eletrônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Filtro.Elétrico
      Definição:
        pt: "Dispositivo linear de duas portas projetado para transmitir componentes espectrais da grandeza de entrada."
        es: "Dispositivo lineal de dos puertos diseñado para transmitir componentes espectrales de la cantidad de entrada."
        en: "Two-port linear device designed to transmit spectral components of the input quantity."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcElectricFlowTreatmentDeviceELECTRONICFILTER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Gerador.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Elétrica
      Definição:
        pt: "Gerador elétrico é um motor que é uma máquina para converter energia mecânica em elétrica."
        es: "Un generador eléctrico es un motor que es una máquina para convertir la energía mecánica en energía eléctrica."
        en: "An electric generator is an engine that is a machine for converting mechanical energy into electrical energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcElectricGenerator ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Gerador.Elétrico.de.Cogeração
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Elétrica
      Definição:
        pt: "Fornecimento combinado de calor e energia, utilizado não só como fonte de energia elétrica, mas também como fonte de aquecimento."
        es: "Suministro combinado de calor y electricidad, utilizado no solo como fuente de energía eléctrica, sino también como fuente de calefacción."
        en: "Combined supply of heat and power, used not only as a source of electrical energy, but also as a source of heating."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcElectricGeneratorCHP ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Gerador.Elétrico.de.Combustível
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Elétrica
      Definição:
        pt: "Gerador elétrico com motor movido a combustível, por exemplo, uma fonte de alimentação de emergência a diesel."
        es: "Generador eléctrico con un motor de combustible, por ejemplo, una fuente de alimentación de emergencia diésel."
        en: "Electric generator with a fuel-powered engine, e.g. a diesel emergency power supply."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcElectricGeneratorENGINEGENERATOR ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Gerador.Elétrico.Independente
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Elétrica
      Definição:
        pt: "Gerador elétrico que não inclui sua fonte de energia cinética, ou seja, um motor."
        es: "Un generador eléctrico que no incluye su fuente de energía cinética, es decir, un motor."
        en: "An electric generator that does not include its kinetic energy source, i.e., an engine."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcElectricGeneratorSTANDALONE ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Dispositivo.Solar
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Solar
      Definição:
        pt: "Gerador elétrico que não inclui sua fonte de energia cinética, ou seja, um motor."
        es: "Un generador eléctrico que no incluye su fuente de energía cinética, es decir, un motor."
        en: "A solar device converts solar radiation into other energy, such as electric current or thermal energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcSolarDevice ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Coletor.Solar
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Solar
      Definição:
        pt: "Gerador elétrico que não inclui sua fonte de energia cinética, ou seja, um motor."
        es: "Un generador eléctrico que no incluye su fuente de energía cinética, es decir, un motor."
        en: "A solar device that converts solar radiation into thermal energy (water heating, etc.)."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcSolarDeviceSOLARCOLLECTOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Painel.Solar
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Gerador.Solar
      Definição:
        pt: "Gerador elétrico que não inclui sua fonte de energia cinética, ou seja, um motor."
        es: "Un generador eléctrico que no incluye su fuente de energía cinética, es decir, un motor."
        en: "A solar device that converts solar radiation into electric current."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcSolarDeviceSOLARPANEL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Interruptor.Simples
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Simples de uma tecla"
        es: "El enchufe es un dispositivo instalado en un punto para recibir uno o más enchufes insertados."
        en: "Socket is a device installed at a point to receive one or more inserted plugs."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Interruptor.Duplo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Duplo"
        es: "Un conector o toma que se utiliza para un dispositivo de audio o visual."
        en: "A jack or connector used for an audio or visual device."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Interruptor.Tripo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Tripo"
        es: "Un conector o toma que se utiliza para un dispositivo de audio o visual."
        en: "A jack or connector used for an audio or visual device."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Interruptor.Paralelo.3W
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Paralelo three‑way"
        es: "El enchufe es un dispositivo instalado en un punto para recibir uno o más enchufes insertados."
        en: "Socket is a device installed at a point to receive one or more inserted plugs."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Interruptor.Paralelo.4W
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Paralelo four‑way"
        es: "El enchufe es un dispositivo instalado en un punto para recibir uno o más enchufes insertados."
        en: "Socket is a device installed at a point to receive one or more inserted plugs."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Interruptor.Dimmer
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Dimmer"
        es: "Un conector o toma que se utiliza para un dispositivo de audio o visual."
        en: "A jack or connector used for an audio or visual device."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Interruptor.Botão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Interruptor.Elétrico
      Definição:
        pt: "Interruptor Botão"
        es: "Un conector o toma que se utiliza para un dispositivo de audio o visual."
        en: "A jack or connector used for an audio or visual device."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSwitchingDevice ] "
      Códigos:
        código.abnt: "[ 3E.26.16.02 ]"

    - Classe: Fusível
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo que abrirá eletricamente o circuito após um período de fluxo de corrente anormal e prolongado."
        es: "Un dispositivo que abrirá eléctricamente el circuito después de un período de flujo de corriente anormal y prolongado."
        en: "A device that will electrically open the circuit after a period of abnormal and prolonged current flow."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceFUSEDISCONNECTOR ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disjuntor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo de proteção interrompe um circuito elétrico quando uma corrente elétrica declarada."
        es: "El dispositivo de protección interrumpe un circuito eléctrico cuando se declara una corriente eléctrica."
        en: "An electrical protection device "
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDevice ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disjuntor.de.Circuito
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo de comutação mecânica capaz de fazer, transportar e interromper correntes sob circui normal."
        es: "Dispositivo mecánico de conmutación capaz de producir, transportar e interrumpir corrientes en circulación normal."
        en: "A mechanical switching device capable of making, transporting and interrupting currents under normal circulation."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceCIRCUITBREAKER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disjuntor.de.Fuga.Terra
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo que abre, fecha ou isola um circuito e tem proteção contra curto-circuito."
        es: "Un dispositivo que abre, cierra o aísla un circuito y tiene protección contra cortocircuitos."
        en: "A device that opens, closes, or isolates a circuit and has short-circuit protection."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceEARTHLEAKAGECIRCUITBREAKER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disjuntor.de.Falha.AntiArco
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo anti-arco é um equipamento que impede o arco elétrico."
        es: "El dispositivo antiarco es un equipo que evita el arco eléctrico."
        en: "Anti-arc device is a piece of equipment that prevents electric arcing."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceANTI_ARCING_DEVICE ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disjuntor.Diferencial.Residual
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo que abre, fecha ou isola um circuito e tem proteção contra curto-circuito e sobrecarga."
        es: "Un dispositivo que abre, cierra o aísla un circuito y tiene protección contra cortocircuitos y sobrecargas."
        en: "A device that opens, closes, or isolates a circuit and has short-circuit and overload protection."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceRESIDUALCURRENTCIRCUITBREAKER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Centelhador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Centelhador é um dispositivo usado para conectar um circuito à terra em caso de falha em circuitos energizados."
        es: "Un espacio de chispa es un dispositivo utilizado para conectar un circuito a tierra en caso de una falla en circuitos activos."
        en: "A spark gap is a device used to connect a circuit to earth in the event of a fault in live circuits."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceSPARKGAP ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Interruptor.de.Aterramento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo de segurança usado para abrir ou fechar um circuito quando não há corrente."
        es: "Un dispositivo de seguridad utilizado para abrir o cerrar un circuito cuando no hay corriente."
        en: "A safety device used to open or close a circuit when there is no current."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceEARTHINGSWITCH ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Interruptor.Diferencial.Residual
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo que abre, fecha ou isola um circuito e não tem proteção contra curto-circuito ou sobrecarga."
        es: "Un dispositivo que abre, cierra o aísla un circuito y no tiene protección contra cortocircuitos o sobrecargas."
        en: "A device that opens, closes, or isolates a circuit and has no protection against short circuit or overload."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceRESIDUALCURRENTSWITCH ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disparador.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Unidade de disparo de dispositivo de proteção interrompe um circuito elétrico numa unidade de interrupção separada."
        es: "La unidad de disparo del dispositivo de protección interrumpe un circuito eléctrico en una unidad de interrupción separada."
        en: "Protective device tripping unit interrupts an electrical circuit in a separate interrupting unit."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnit ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disparador.Eletromagnético
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Unidade de disparo ativada por ação eletromagnética."
        es: "Unidad de disparo activada por acción electromagnética."
        en: "Trigger unit activated by electromagnetic action."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitELECTROMAGNETIC ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disparador.Eletrônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Unidade de disparo ativada por ação eletrônica."
        es: "Unidad de disparo activada por acción electrónica."
        en: "Trigger unit activated by electronic action."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitELECTRONIC ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disparador.de.Corrente.Residual
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Unidade de disparo ativada pela detecção de corrente residual."
        es: "Unidad de disparo activada por detección de corriente residual."
        en: "Trigger unit activated by residual current detection."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitRESIDUALCURRENT ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Disparador.Térmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Unidade de disparo ativada por ação térmica."
        es: "Unidad de disparo activado térmicamente."
        en: "Thermal-activated trigger unit."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitTHERMAL ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Varistor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Dispositivo de proteção contra surtos de alta tensão."
        es: "Dispositivo de protección contra sobretensiones de alto voltaje."
        en: "High voltage surge protection device."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceVARISTOR ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Limitador.de.Tensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Protetor.Elétrico
      Definição:
        pt: "Limitador de voltagem é um equipamento que impede a sobrecarga de tensão."
        es: "El limitador de voltaje es un equipo que evita la sobrecarga de voltaje."
        en: "Voltage limiter is a piece of equipment that prevents voltage overload."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceVOLTAGELIMITER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Medidores
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "Localizaçção dos medidores de energia elétrica"
        es: "Local de los medidores de energía eléctrica"
        en: "Location of electricity meters"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.Geral.BT
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QGBT - Recebe a alimentação da rede e distribui para quadros menores."
        es: "QGBT - Recibe energía de la red y la distribuye a cuadros menores"
        en: "QGBT - Receives power from the grid and distributes it to smaller boards."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Circuitos
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QDC - Distribui energia para circuitos finais de iluminação, tomadas, ar-condicionado"
        es: "QDC - Distribuye la energía a los circuitos finales de iluminación, enchufes y aire acondicionado"
        en: "QDC - Distributes power to final lighting circuits, outlets, air conditioning"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoardDISTRIBUTIONBOARD ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Transferência
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QTA - Faz a transferência automática de comutação entre a rede urbana e o gerador predial para garantir serviços críticos"
        es: "QTA - Cambia automáticamente entre la red urbana y el generador del edificio para garantizar servicios críticos"
        en: "QTA - Automatically switches between the urban grid and the building generator to ensure critical services"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Comando
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QDCC - Quadro de Comando e Controle com dispositivos de automação, relés, CLPs, contatoras e temporizadores"
        es: "QDCC - Cuadro de mando y control con dispositivos de automatización, relés, PLCs, contactores y temporizadores"
        en: "QDCC - Command and Control Panel with automation devices, relays, PLCs, contactors and timers"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Força
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QDF - Alimenta cargas de potência de motores, compressores, bombas"
        es: "QDF - Alimenta cargas de potencia de motores, compresores, bombas"
        en: "QDF - Powers power loads of motors, compressors, pumps"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Serviços
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QSP - Quadro de serviços prediais como comandos de bombas, iluminação de áreas comuns, portões, etc."
        es: "QSP - Cuadro de servicios del edificio como controles de bombas, iluminación de áreas comunes, puertas, etc."
        en: "QSP - Building services such as pump controls, lighting of common areas, gates, etc."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoardMOTORCONTROLCENTRE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.Photovoltáico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QSOL - Quadro com elementos de sistemas photovoltáicos"
        es: "QSOL - Cuadro de sistemas fotovoltaicos"
        en: "QSOL - Photovoltaic system panel"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Quadro.de.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Distribuidor.Elétrica
      Definição:
        pt: "QL - Quadro de Iluminação geral ou de emergência"
        es: "QL - Cuadro de iluminación general o de emergencia"
        en: "QL - General or Emergency Lighting Panel"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcElectricDistributionBoard ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Tomada é um dispositivo instalado num ponto para receber um ou mais plugues inseridos."
        es: "El enchufe es un dispositivo instalado en un punto para recibir uno o más enchufes insertados."
        en: "Socket is a device installed at a point to receive one or more inserted plugs."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutlet ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.AudioVídeo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Tomada ou conector usada para um áudio ou dispositivo visual."
        es: "Un conector o toma que se utiliza para un dispositivo de audio o visual."
        en: "A jack or connector used for an audio or visual device."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletAUDIOVISUALOUTLET ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Tomada ou conector usada para equipamentos de comunicação de conexão."
        es: "Zócalo o conector utilizado para conectar equipos de comunicación."
        en: "Socket or connector used for connecting communication equipment."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletCOMMUNICATIONSOUTLET ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Tomada ou conector para dados usada para conectar equipamentos de comunicações de dados."
        es: "Un conector o toma de datos que se utiliza para conectar equipos de comunicaciones de datos."
        en: "A data jack or connector used to connect data communications equipment."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletDATAOUTLET ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.Potência
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Tomada ou conector usada para dispositivos elétricos que requerem energia."
        es: "Toma de corriente o conector utilizado para dispositivos eléctricos que requieren energía."
        en: "Outlet or connector used for electrical devices that require power."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletPOWEROUTLET ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.Telefone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Tomada usada para conectar equipamentos de comunicações telefônicas."
        es: "Enchufe utilizado para conectar equipos de comunicaciones telefónicas."
        en: "Socket used to connect telephone communications equipment."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletTELEPHONEOUTLET ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Tomada.de.Rede
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Tomada.Elétrica
      Definição:
        pt: "Porta fornece os meios para um elemento se conectar a outros elementos."
        es: "Proporciona los medios para que un elemento se conecte con otros elementos."
        en: "Port provides the means for an element to connect to other elements."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcPort ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador é um dispositivo estacionário indutivo que transfere energia elétrica de um circuito."
        es: "Un transformador es un dispositivo inductivo estacionario que transfiere energía eléctrica desde un circuito."
        en: "A transformer is a stationary inductive device that transfers electrical energy from a circuit."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformer ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Chave
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Converte corrente contínua (CC) que não utiliza um link intermediário de corrente alternada (CA), proporciona tensão de saída variável."
        es: "Convierte la corriente continua (CC) que no utiliza un enlace intermedio de corriente alterna (CA), proporciona voltaje de salida variable."
        en: "Converts direct current (DC) that does not use an alternating current (AC) intermediate link, provides variable output voltage."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerCHOPPER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Combinação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador que muda diferentes quantidades entre os circuitos."
        es: "Transformador que cambia diferentes cantidades entre circuitos."
        en: "Transformer that changes different amounts between circuits."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerCOMBINED ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Corrente
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador que muda a corrente entre circuitos."
        es: "Transformador que cambia la corriente entre circuitos."
        en: "Transformer that changes current between circuits."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerCURRENT ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Frequência
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador que muda a frequência entre circuitos."
        es: "Transformador que cambia de frecuencia entre circuitos."
        en: "Transformer that changes frequency between circuits."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerFREQUENCY ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Inversão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador que converte de corrente contínua (CC) em corrente alternada (CA)."
        es: "Un transformador que convierte de corriente continua (CC) a corriente alterna (CA)."
        en: "A transformer that converts from direct current (DC) to alternating current (AC)."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerINVERTER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Retificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador que converte de corrente alternada (CA) em corrente contínua (CC)."
        es: "Un transformador que convierte de corriente alterna (CA) a corriente continua (CC)."
        en: "A transformer that converts from alternating current (AC) to direct current (DC)."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerRECTIFIER ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.de.Voltagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Transformador que altera a tensão entre os circuitos."
        es: "Transformador que cambia el voltaje entre circuitos."
        en: "Transformer that changes the voltage between circuits."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcTransformerVOLTAGE ] "
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Transformador.Analítico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.Elétricos
        Niv4: Elemento.Transformador.Elétrica
      Definição:
        pt: "Feeder elétrico."
        es: "Feeder eléctrico."
        en: "Electric feeder."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalAnalyticalFeeder ]"
        classe.ifc: "[ IfcTransformer ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba Elétrica"
        es: "Bomba Eléctrica"
        en: "Electrical Pump"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPump ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.Circuladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba Circuladora"
        es: "Bomba Circuladora"
        en: "Electrical Pump of Circulator"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpCIRCULATOR ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.de.Carcaça.Bipartida
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba de Carcaça Bipartida"
        es: "Bomba de Casco Bipartida"
        en: "Electrical Pump of splitcase"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpSPLITCASE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.de.Drenagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba de Drenagem"
        es: "Bomba de Drenaje"
        en: "Electrical Pump of sump"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpSUMPPUMP ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.de.Sucção
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba de Sucção"
        es: "Bomba de Succión"
        en: "Electrical Pump of endsuction"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpENDSUCTION ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.de.Turbina.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba de Turbina Vertical"
        es: "Bomba de Turbina Vertical"
        en: "Electrical Pump vertical turbine"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpVERTICALTURBINE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.Submersível
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba Submersível"
        es: "Bomba Sumergible"
        en: "Electrical Pump submersible"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpSUBMERSIBLEPUMP ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Bomba.Vertical.Alinhada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Bomba.Elétrica
      Definição:
        pt: "Bomba Vertical Alinhada"
        es: "Bomba Vertical Aliñada"
        en: "Electrical Pump of vertical in line"
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcPumpVERTICALINLINE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Elevador.Hidráulico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Elevador
      Definição:
        pt: "Elevador para poucos andares sem transporte de cargas pesadas"
        es: "Ascensor para pocos pisos sin transporte de cargas pesadas"
        en: "Elevator to a few floors without carrying heavy loads"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Elevador.MR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Elevador
      Definição:
        pt: "Elevador de tração com casa de máquinas"
        es: "Ascensor de tracción con sala de máquinas"
        en: "Traction Elevator with Machine Room"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Elevador.MRL
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Elevador
      Definição:
        pt: "Elevador com roldana de içamento sem casa de máquinas"
        es: "Ascensor con sistema de izamiento mediante roldana y sin sala de máquinas"
        en: "Elevator with hoisting pulley without machine room"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Plataforma
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Elevador
      Definição:
        pt: "Plataforma de elevação"
        es: "Plataforma"
        en: "Lifting Platform"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Plataforma.Articulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Elevador
      Definição:
        pt: "Plataforma de elevação articulada"
        es: "Plataforma de elevación articulada"
        en: "Articulated lifting platform"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Plataforma.Cesto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Elevador
      Definição:
        pt: "Plataforma de elevação com cesto"
        es: "Plataforma de elevación con cesto"
        en: "Basket lifting platform"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Máquina.de.Combustão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Máquina.Combustão
      Definição:
        pt: "Motor que converte combustível em energia mecânica por meio da combustão"
        es: "Motor que convierte combustible en energía mecánica mediante combustión"
        en: "Engine that converts fuel into mechanical energy through combustion"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEngine ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Máquina.de.Combustão.Externa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Máquina.Combustão
      Definição:
        pt: "Motor que converte combustível em energia mecânica por meio da combustão externa"
        es: "Motor que convierte combustible en energía mecánica mediante combustión externa"
        en: "Engine that converts fuel into mechanical energy through external combustion"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEngineEXTERNALCOMBUSTION ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Máquina.de.Combustão.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Máquina.Combustão
      Definição:
        pt: "Motor que converte combustível em energia mecânica por meio da combustão interna"
        es: "Motor que convierte combustible en energía mecánica mediante combustión interna"
        en: "Engine that converts fuel into mechanical energy through internal combustion"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEngineINTERNALCOMBUSTION ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Motor.de.Combustão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Motor.Combustão
      Definição:
        pt: "Motor de combustão"
        es: "Motor de combustión"
        en: "Combustion engine"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnection ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Motor.de.Acoplamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Motor.Combustão
      Definição:
        pt: "Motor de acoplamento"
        es: "Motor de acoplamiento"
        en: "Coupling motor"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnectionCOUPLING ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Motor.de.Acionamento.Correia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Motor.Combustão
      Definição:
        pt: "Motor de acionamento por correia"
        es: "Motor de transmisión por correa"
        en: "Belt drive motor"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnectionBELTDRIVE ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Motor.de.Acionamento.Direto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Combustão
        Niv4: Elemento.Motor.Combustão
      Definição:
        pt: "Motor de acionamento direto"
        es: "Motor de accionamiento directo"
        en: "Direct drive motor"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnectionDIRECTDRIVE ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Motor.Eléctrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Motor.Elétrico
      Definição:
        pt: "Motor elétrico é um motor que é uma máquina para converter energia elétrica em energia mecânica."
        es: "El motor eléctrico es un motor que es una máquina para convertir la energía eléctrica en energía mecánica."
        en: "Electric motor is a motor that is a machine for converting electrical energy into mechanical energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricMotor ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Motor.Eléctrico.DC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Motor.Elétrico
      Definição:
        pt: "Motor que usa energia de corrente contínua (CC) gerada ou retificada."
        es: "Motor que utiliza energía de corriente continua (CC) generada o rectificada."
        en: "Motor that uses direct current (DC) power generated or rectified."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricMotorDC ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Motor.Eléctrico.Assíncrono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Motor.Elétrico
      Definição:
        pt: "Motor de corrente alternada no qual o enrolamento primário num membro (geralmente o estator)."
        es: "Motor de corriente alterna en el que el devanado primario en un miembro (generalmente el estator)."
        en: "Alternating current motor in which the primary winding on a member (usually the stator)."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricMotorINDUCTION ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Motor.Eléctrico.Trifásico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Motor.Elétrico
      Definição:
        pt: "Motor de indução bifásico ou trifásico no qual os enrolamentos, um para cada fase, são divididos uniformemente."
        es: "Motor de inducción bifásico o trifásico en el que los devanados, uno para cada fase, se dividen uniformemente."
        en: "Two-phase or three-phase induction motor in which the windings, one for each phase, are evenly divided."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricMotorPOLYPHASE ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Motor.Eléctrico.Síncrono.de.Relutância
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Motor.Elétrico
      Definição:
        pt: "Motor síncrono com um design especial de rotor que alinha diretamente o rotor com o rotor rotativo."
        es: "Motor síncrono con un diseño de rotor especial que alinea directamente el rotor con el rotor giratorio."
        en: "Synchronous motor with a special rotor design that directly aligns the rotor with the rotating rotor."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricMotorRELUCTANCESYNCHRONOUS ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Motor.Eléctrico.Síncrono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Energia
        Niv3: Elementos.FM.Elétricos
        Niv4: Elemento.Motor.Elétrico
      Definição:
        pt: "Motor que opera a uma velocidade constante até a carga total."
        es: "Motor que funciona a una velocidad constante hasta plena carga."
        en: "Motor that operates at a constant speed until full load."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricMotorSYNCHRONOUS ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: BackBone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Sistemas.Telecom
        Niv4: Sistema.de.Rede
      Definição:
        pt: "BackBone de alimentação da rede de dados interna."
        es: "Sistema Eléctrico de Iluminación"
        en: "Electrical Lighting System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Rede.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Sistemas.Telecom
        Niv4: Sistema.de.Rede
      Definição:
        pt: "Rede de dados interna para intranet."
        es: "Sistema Eléctrico de Iluminación"
        en: "Electrical Lighting System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Rede.Dados.Alta.Velocidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Sistemas.Telecom
        Niv4: Sistema.de.Rede
      Definição:
        pt: "Rede de dados interna para intranet de alta velocidade."
        es: "Sistema Eléctrico "
        en: "Electrical System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Rede.Fibra.Ótica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Sistemas.Telecom
        Niv4: Sistema.de.Rede
      Definição:
        pt: "Rede de dados interna de fibra ótica"
        es: "Sistema Eléctrico de Fuerza"
        en: "Electric Power System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Rede.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Sistemas.Telecom
        Niv4: Sistema.de.Rede
      Definição:
        pt: "Rede de dados interna de segurança."
        es: "Sistema Eléctrico de Generación Solar"
        en: "Solar Generation Electric System"
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Aparelho.Avi
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Aparelho audiovisual é um dispositivo que exibe, captura, transmite ou recebe áudio ou vídeo."
        es: "Un dispositivo audiovisual es un dispositivo que muestra, captura, transmite o recibe audio o vídeo."
        en: "An audio-visual device is a device that displays, captures, transmits, or receives audio or video."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Amplificador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo que recebe um sinal de áudio e o amplifica para ser reproduzido por meio de alto-falantes."
        es: "Un dispositivo que recibe una señal de audio y la amplifica para ser reproducida a través de altavoces."
        en: "A device that receives an audio signal and amplifies it to be played through speakers."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceAMPLIFIER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Câmera
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo que grava imagens, seja como uma fotografia estática ou como imagens em movimento."
        es: "Un dispositivo que graba imágenes, ya sea como una fotografía fija o como imágenes en movimiento."
        en: "A device that records images, either as a still photograph or as moving images."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceCAMERA ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Comunicador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Terminal de comunicação é um dispositivo de comunicação de áudio que geralmente é instalado ao longo do transporte."
        es: "El terminal de comunicación es un dispositivo de comunicación de audio que generalmente se instala a lo largo del transporte."
        en: "Communication terminal is an audio communication device that is usually installed along transportation."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices : OST_CommunicationDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceCOMMUNICATIONTERMINAL ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Monitor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo eletrônico que representa informações em forma visual, como uma tela plana."
        es: "Un dispositivo electrónico que representa información en forma visual, como una pantalla plana."
        en: "An electronic device that represents information in visual form, such as a flat screen."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceDISPLAY ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Microfone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Transdutor ou sensor acústico para elétrico que converte o som num sinal elétrico."
        es: "Transductor o sensor acústico a eléctrico que convierte el sonido en una señal eléctrica."
        en: "An acoustic-to-electrical transducer or sensor that converts sound into an electrical signal."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceMICROPHONE ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Reprodutor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo que reproduz conteúdo de áudio e/ou vídeo diretamente ou para outro dispositivo, possuindo mídia de armazenamento."
        es: "Un dispositivo que reproduce contenido de audio y/o video directamente o en otro dispositivo, con medios de almacenamiento."
        en: "A device that plays audio and/or video content directly or on another device, with storage media."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliancePLAYER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Projetor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Aparelho para projetar uma imagem numa tela."
        es: "Dispositivo para proyectar una imagen en una pantalla."
        en: "Device for projecting an image onto a screen."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliancePROJECTOR ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Receptor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo que recebe sinais de áudio e/ou vídeo, comuta fontes e amplifica sinais para reprodução."
        es: "Dispositivo que recibe señales de audio y/o vídeo, cambia de fuente y amplifica las señales para su reproducción."
        en: "A device that receives audio and/or video signals, switches sources, and amplifies signals for playback."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceRECEIVER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Gravador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Equipamento de gravação é um dispositivo que grava chamadas telefônicas ou outros tipos de dados de áudio."
        es: "El equipo de grabación es un dispositivo que graba llamadas telefónicas u otros tipos de datos de audio."
        en: "Recording equipment is a device that records phone calls or other types of audio data."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceRECORDINGEQUIPMENT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: AltoFalante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Alto-falante ou sistema de alto-falantes."
        es: "Altavoz o sistema de altavoces."
        en: "Speaker, speaker, or speaker system."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceSPEAKER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Equalizador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo que recebe sinais de áudio e/ou vídeo, alterna fontes e transmite sinais."
        es: "Un dispositivo que recibe señales de audio y/o video, cambia de fuente y transmite señales."
        en: "A device that receives audio and/or video signals, switches sources, and transmits signals."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceSWITCHER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Telefone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Dispositivo de telecomunicações usado para transmitir e receber som e, opcionalmente, vídeo."
        es: "Dispositivo de telecomunicaciones utilizado para transmitir y recibir sonido y, opcionalmente, vídeo."
        en: "A telecommunications device used to transmit and receive sound and, optionally, video."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices : OST_CommunicationDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceTELEPHONE ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Sintonizador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.AudioVideo
        Niv4: Elemento.Aparelho.Avi
      Definição:
        pt: "Receptor eletrônico que detecta, demodula e amplifica sinais transmitidos."
        es: "Receptor electrónico que detecta, demodula y amplifica las señales transmitidas."
        en: "Electronic receiver that detects, demodulates, and amplifies transmitted signals."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualApplianceTUNER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Chamada.Enfermagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Comunicador.Hospitalar
      Definição:
        pt: "Dispositivo de comunicação hospitalar para enfermagem "
        es: "Dispositivo de comunicación de llamada hospitalar para enfermerías"
        en: "Hospital Communication Device for Nursing"
      Elementos:
        categoria.revit: "[ OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Interfone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Interfonia
      Definição:
        pt: "Interfone de comunicação de auxílio ou apoio"
        es: "Intercomunicador de apoyo o asistencia"
        en: "Assistive or supportive communication intercom"
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance ]"
      Códigos:
        código.abnt: "[ 3E.64.08 ]"

    - Classe: Interfone.Elevador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Interfonia
      Definição:
        pt: "Interfone de comunicação de auxílio ou apoio em elevadores"
        es: "Intercomunicador de apoyo o asistencia de ascensores"
        en: "Elevator support or assistance communication intercom"
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance ]"
      Códigos:
        código.abnt: "[ 3E.64.08 ]"

    - Classe: Caixa.Eletrônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Banco.Eletrônico
      Definição:
        pt: "Terminal eletrônico para transações bancárias"
        es: "Terminal electrónico para transacciones bancarias"
        en: "Electronic terminal for banking transactions"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcCommunicationsAppliance ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Totem.Info
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Totem.Dinâmico
      Definição:
        pt: "Totem ou sinalizador genérico dinâmico."
        es: "Tótem o bandera genérica dinámica."
        en: "Totem or dynamic generic flag."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Totem.Audio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Totem.Dinâmico
      Definição:
        pt: "Totem ou sinalizador que transmite informação por som"
        es: "Tótem o baliza que transmite información por sonido"
        en: "Totem or beacon that transmits information by sound"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSignalAUDIO ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Totem.Video
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Totem.Dinâmico
      Definição:
        pt: "Totem ou sinalizador que transmite informação por videos, imagens ou elementos lumínicos"
        es: "Tótem o baliza que transmite información a través de vídeos, imágenes o elementos de iluminación"
        en: "Totem or beacon that transmits information through videos, images or lighting elements"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSignalVISUAL ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Totem.Mixto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Totem.Dinâmico
      Definição:
        pt: "Totem ou sinalizador que transmite informação combinando imagem e som"
        es: "Tótem o baliza que transmite información combinando imagen y sonido"
        en: "Totem or beacon that transmits information by combining image and sound"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcSignalMIXED ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Placa.Info
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Placa.Estática
      Definição:
        pt: "Um painel ou placa com informação textual de referência"
        es: "Un panel o placa con información de referencia textual"
        en: "A panel or plaque with textual reference information"
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSign ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Placa.Textual
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Placa.Estática
      Definição:
        pt: "Um painel ou placa com informação textual de referência"
        es: "Un panel o placa con información de referencia textual"
        en: "A panel or plaque with textual reference information"
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignMARKER ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Placa.Reflexiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Placa.Estática
      Definição:
        pt: "Um painel ou placa de superfície reflexiva ou retrorrefletivas. Placas de trânsito, segurança em estradas ou obras com visibilidade aumentada em baixa luz"
        es: "Un panel o placa de superficie reflectante o retroreflectante. Señales de tráfico, seguridad vial o de obras con mayor visibilidad en condiciones de poca luz"
        en: "A reflective or retroreflective surface panel or plate. Traffic, road safety, or construction signs with increased visibility in low light"
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignMIRROR ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Placa.Íconica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Placa.Estática
      Definição:
        pt: "Um painel ou placa pictórica ou símbólica de comunicação mais universal. Sinalização de segurança com pictogramas ou acessíveis para PNE"
        es: "Un panel o placa pictórica o simbólica de comunicación más universal. Señalización de seguridad con pictogramas o accesible para PNE"
        en: "A more universal communication pictorial or symbolic panel or sign. Safety signage with pictograms or accessible for PNE"
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignPICTORAL ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

    - Classe: Poste.Reflexivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Poste.Urbano
      Definição:
        pt: "Um poste urbano com informação em superfície reflexiva ou retrorrefletiva. Placas de ruas, por exemplo."
        es: "Un poste urbano con información sobre una superficie reflectante o retroreflectante. Por ejemplo, las señales de tráfico."
        en: "An urban pole with information on a reflective or retroreflective surface. Street signs, for example."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignMIRROR ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Poste.Luminoso
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Poste.Urbano
      Definição:
        pt: "Um poste urbano luminoso com informação. Placas de ruas com iluminação, por exemplo."
        es: "Una farola urbana luminosa con información. Por ejemplo, señales de tráfico con iluminación."
        en: "A luminous urban pole with information. Street signs with lighting, for example."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignalMIXED ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Poste.Vigilância
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Poste.Urbano
      Definição:
        pt: "Um poste urbano para monitoração com câmera ou dispositivo sonoro de vigilância. "
        es: "Un poste urbano para monitorizar con una cámara o un dispositivo de sonido de vigilancia."
        en: "An urban surveillance pole."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignalMIXED ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Conector.Genérico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Conectores.InOut
      Definição:
        pt: "Tomada é um dispositivo instalado num ponto para receber um ou mais plugues inseridos."
        es: "El enchufe es un dispositivo instalado en un punto para recibir uno o más enchufes insertados."
        en: "Socket is a device installed at a point to receive one or more inserted plugs."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutlet ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Conector.de.Audio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Conector.InOut
      Definição:
        pt: "Tomada ou conector usada para um áudio ou dispositivo visual."
        es: "Un conector o toma que se utiliza para un dispositivo de audio o visual."
        en: "A jack or connector used for an audio or visual device."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletAUDIOVISUALOUTLET ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Conector.de.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Conector.InOut
      Definição:
        pt: "Tomada ou conector usada para equipamentos de comunicação de conexão."
        es: "Zócalo o conector utilizado para conectar equipos de comunicación."
        en: "Socket or connector used for connecting communication equipment."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletCOMMUNICATIONSOUTLET ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Conector.de.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Conector.InOut
      Definição:
        pt: "Tomada ou conector para dados usada para conectar equipamentos de comunicações de dados."
        es: "Un conector o toma de datos que se utiliza para conectar equipos de comunicaciones de datos."
        en: "A data jack or connector used to connect data communications equipment."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletDATAOUTLET ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Conector.de.Energia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Conector.InOut
      Definição:
        pt: "Tomada ou conector usada para dispositivos elétricos que requerem energia."
        es: "Toma de corriente o conector utilizado para dispositivos eléctricos que requieren energía."
        en: "Outlet or connector used for electrical devices that require power."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletPOWEROUTLET ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Conector.de.Telefonia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Comunicação
        Niv4: Elemento.Conector.InOut
      Definição:
        pt: "Tomada usada para conectar equipamentos de comunicações telefônicas."
        es: "Enchufe utilizado para conectar equipos de comunicaciones telefónicas."
        en: "Socket used to connect telephone communications equipment."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcOutletTELEPHONEOUTLET ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Aparelho.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Aparelho de comunicações transmite e recebe informações eletrônicas ou digitais como dados ou som."
        es: "El dispositivo de comunicación transmite y recibe información electrónica o digital, como datos o sonido."
        en: "Communications device transmits and receives electronic or digital information such as data or sound."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Antena
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Transdutor projetado para transmitir ou receber ondas eletromagnéticas."
        es: "Transductor diseñado para transmitir o recibir ondas electromagnéticas."
        en: "Transducer designed to transmit or receive electromagnetic waves."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceANTENNA ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Autômato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Dispositivo artificial de ação automática, cujo comportamento é governado de maneira gradual."
        es: "Dispositivo artificial de acción automática, cuyo comportamiento se rige gradualmente."
        en: "Artificial device of automatic action, whose behavior is governed gradually."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceAUTOMATON ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Computador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Computador de mesa, portátil, 'tablet' ou outro tipo de computador que pode ser movido de um lugar."
        es: "Computadora de escritorio, portátil, tableta u otro tipo de computadora que se pueda mover de un solo lugar."
        en: "Desktop computer, laptop, tablet or other type of computer that can be moved from one place."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceCOMPUTER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Fax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Máquina que tem a função principal de transmitir uma cópia fac-símile de material impresso."
        es: "Máquina que tiene como función principal transmitir una copia facsímil de material impreso."
        en: "Machine that has the main function of transmitting a facsimile copy of printed material."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceFAX ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Modem
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Modem (de modulador-demodulador) é um dispositivo que modula um sinal de portadora analógica para codificar."
        es: "Un módem (modulador-demodulador) es un dispositivo que modula una señal portadora analógica para codificar."
        en: "A modem (modulator-demodulator) is a device that modulates an analog carrier signal to encode."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceMODEM ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Gateway
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Gateway conecta vários segmentoss de rede com diferentes protocolos em todas as camadas (camadas 1-7)."
        es: "La puerta de enlace conecta múltiples segmentos de red con diferentes protocolos en todas las capas (capas 1-7)."
        en: "Gateway connects multiple network segments with different protocols at all layers (layers 1-7)."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceGATEWAY ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Periférico.Inteligente
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Periférico inteligente é um dispositivo que oferece uma variedade de recursos especializados."
        es: "El periférico inteligente es un dispositivo que ofrece una variedad de funciones especializadas."
        en: "Smart peripheral is a device that offers a variety of specialized features."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceINTELLIGENTPERIPHERAL ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Linha.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "A unidade eletrônica de linha (leu) é a interface entre a baliza e o intertravamento na ferrovia."
        es: "La unidad de línea electrónica (leu) es la interfaz entre la baliza y el enclavamiento en el ferrocarril."
        en: "The electronic line unit (leu) is the interface between the beacon and the interlock on the railroad."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceLINESIDEELECTRONICUNIT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Network.IP
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Equipamento de rede ip é um dispositivo que fornece canal de transmissão de dados ip para subsistemas de telecomunicações."
        es: "El equipo de red IP es un dispositivo que proporciona un canal de transmisión de datos IP para subsistemas de telecomunicaciones."
        en: "IP network equipment is a device that provides IP data transmission channel for telecommunications subsystems."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceIPNETWORKEQUIPMENT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Network.App
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Dispositivo de rede executa uma função dedicada, como proteção de firewall, filtragem de conteúdo."
        es: "El dispositivo de red realiza una función dedicada, como protección de firewall, filtrado de contenido."
        en: "Network device performs a dedicated function, such as firewall protection, content filtering."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceNETWORKAPPLIANCE ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Network.Bridge
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Ponte de rede conecta vários segmentoss de rede na camada de enlace de dados (camada 2) do modo osi."
        es: "El puente de red conecta múltiples segmentos de red en la capa de enlace de datos (capa 2) del modo OSI."
        en: "Network bridging connects multiple network segments at the data link layer (layer 2) of OSI mode."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceNETWORKBRIDGE ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Network.Hub
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Hub de rede conecta vários segmentoss de rede na camada física (camada 1) do modelo osi."
        es: "Network Hub conecta varios segmentos de red en la capa física (capa 1) del modelo OSI."
        en: "Network Hub connects multiple network segments at the physical layer (layer 1) of the OSI model."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceNETWORKHUB ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Rede.Óptica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Unidade de rede óptica é um tipo de equipamento de conexão de rede de transmissão óptica."
        es: "La unidad de red óptica es un tipo de equipo de conexión de red de transmisión óptica."
        en: "Optical network unit is a kind of optical transmission network connection equipment."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceOPTICALNETWORKUNIT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.RBC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Centro de Blocos de Rádio é um dispositivo de computação especializado em sistemas de ferrovias."
        es: "El centro de bloques de radio es un dispositivo informático especializado en ferrocarriles."
        en: "Radio Block Center is a computing device specialized in railway systems."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceRADIOBLOCKCENTER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Terminal.Óptico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Terminal de linha óptica é um ponto final do provedor de serviços de uma rede óptica passiva ou ativa."
        es: "El terminal de línea óptica es un punto final del proveedor de servicios de una red óptica pasiva o activa."
        en: "Optical line terminal is a service provider endpoint of a passive or active optical network."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceOPTICALLINETERMINAL ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Scanner
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Máquina que tem a função principal de digitalizar o conteúdo do material impresso e convertê-lo."
        es: "Máquina que tiene como función principal digitalizar el contenido del material impreso y convertirlo."
        en: "Machine that has the main function of digitizing the content of the printed material and converting it."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceSCANNER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Impressora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Máquina que tem a função principal de imprimir texto e/ou gráficos em papel ou outra mídia."
        es: "Máquina que tiene como función principal imprimir texto y/o gráficos en papel u otros soportes."
        en: "Machine that has the main function of printing text and/or graphics on paper or other media."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliancePRINTER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Repetidor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Repetidor é um dispositivo eletrônico que recebe um sinal e o retransmite num nível mais alto."
        es: "Un repetidor es un dispositivo electrónico que recibe una señal y la transmite a un nivel superior."
        en: "A repeater is an electronic device that receives a signal and relays it at a higher level."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceREPEATER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Roteador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Roteador é um dispositivo de rede cujo software e hardware são geralmente adaptados às tarefas de roteamento."
        es: "Un router es un dispositivo de red cuyo software y hardware suelen estar adaptados a las tareas de enrutamiento."
        en: "A router is a network device whose software and hardware are usually adapted to routing tasks."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceROUTER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Telecomando
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Sistema de envio de comando para controlar e monitorar os interruptores e disjuntores ou sistemas diretamente."
        es: "Sistema de despacho de comandos para controlar y monitorear los interruptores y disyuntores o sistemas directamente."
        en: "Command dispatch system to control and monitor the switches and circuit breakers or systems directly."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceTELECOMMAND ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Central.Telefônica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Central telefônica é um dispositivo que garante o roteamento de chamadas telefônicas e comunicações."
        es: "La centralita es un dispositivo que garantiza el enrutamiento de las llamadas telefónicas y las comunicaciones."
        en: "Switchboard is a device that ensures the routing of phone calls and communications."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceTELEPHONYEXCHANGE ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Componente.Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Componente de transição é um dispositivo ativo menor que converte sinais elétricos em sinais ópticos."
        es: "El componente de transición es un dispositivo activo más pequeño que convierte las señales eléctricas en señales ópticas."
        en: "Transition component is a smaller active device that converts electrical signals into optical signals."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceTRANSITIONCOMPONENT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Transponder
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Dispositivo de comunicação, monitoramento ou controle de recepção de sinal."
        es: "Un dispositivo para la comunicación, monitoreo o control de la recepción de señales."
        en: "A device for communication, monitoring or control of signal reception."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceTRANSPONDER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.De.Transporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Fixo
      Definição:
        pt: "Equipamento de transporte é um elemento de rede responsável por fornecer funcionalidade de transporte."
        es: "El equipo de transporte es un elemento de la red responsable de proporcionar la funcionalidad del transporte."
        en: "Transportation equipment is a network element responsible for providing transportation functionality."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcCommunicationsApplianceTRANSPORTEQUIPMENT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Aparelho.Móvil
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Aparelho de telecomunicações móveis é um dispositivo que transmite, converte, amplifica ou recebe sinais."
        es: "Un dispositivo de telecomunicaciones móviles es un dispositivo que transmite, convierte, amplifica o recibe señales."
        en: "A mobile telecommunications device is a device that transmits, converts, amplifies, or receives signals."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsAppliance ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Ponto.de.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Ponto de acesso é um dispositivo que permite que dispositivos sem fio se conectem a uma rede com fio."
        es: "Un punto de acceso es un dispositivo que permite que los dispositivos inalámbricos se conecten a una red cableada."
        en: "An access point is a device that allows wireless devices to connect to a wired network."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceACCESSPOINT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Unidade.Banda.Base
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Unidade de banda base é um componente de uma estação transceptora de base distribuída."
        es: "Una unidad de banda base es un componente de una estación transceptora base distribuida."
        en: "A baseband unit is a component of a distributed base transceiver station."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceBASEBANDUNIT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Base.Transceive
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Estação transceptora base (bts) é um componente de rede que atende a uma célula."
        es: "La estación transceptora base (BTS) es un componente de red que sirve a una celda."
        en: "Base transceiver station (bts) is a network component that serves a cell."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceBASETRANSCEIVE ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: E.Utran.Node.B
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Nó e-utran b é um componente de rede lógica que serve a uma ou mais células e-utran."
        es: "El nodo E-utran b es un componente de red lógica que sirve a una o más células e-utran."
        en: "E-utran node b is a logical network component that serves one or more e-utran cells."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceE_UTRAN_NODE_B ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Gateway.GPRS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "O nó de suporte gprs do gateway é um componente da rede principal gprs que estende o gsm."
        es: "El nodo de soporte gprs de puerta de enlace es un componente de la red central gprs que extiende gsm."
        en: "The gateway gprs support node is a component of the gprs core network that extends gsm."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceGATEWAY_GPRS_S ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Unidade.Master
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Unidade mestre é um componente de um repetidor para acoplar sinais de estação base."
        es: "Una unidad maestra es un componente de un repetidor para acoplar señales de estación base."
        en: "A master unit is a component of a repeater for coupling base station signals."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceMASTERUNIT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Mobile.Switch.In
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "O centro de comutação móvel (msc) constitui a interface entre o sistema de rádio e o sistema de comutação fixa."
        es: "El centro móvil de conmutación (MSC) es la interfaz entre el sistema radioeléctrico y el sistema de conmutación fijo."
        en: "The mobile switching centre (MSC) is the interface between the radio system and the fixed switching system."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceMOBILESWITCHIN ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Servidor.MSC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "O servidor msc compreende principalmente as partes de controle de chamadas (CC) e controle de mobilidade de um comutador móvel."
        es: "El servidor msc comprende principalmente las partes de control de llamadas (CC) y control de movilidad de un conmutador móvil."
        en: "The msc server primarily comprises the call control (CC) and mobility control portions of a mobile switch."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceMSCSERVER ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Controlador.PCU
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Unidade de controle de pacotes executa algumas das tarefas de processamento do controlador da estação base para pacotes."
        es: "La unidad de control de paquetes realiza algunas de las tareas de procesamiento del controlador de la estación base para paquetes."
        en: "Packet Control Unit performs some of the processing tasks of the base station controller for packets."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsAppliancePACKETCONTROLU ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Remote.Radio.Uni
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Unidade de rádio remota é um componente de uma estação transceptora de base distribuída."
        es: "Una unidad de radio remota es un componente de una estación transceptora base distribuida."
        en: "A remote radio unit is a component of a distributed base transceiver station."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceREMOTERADIOUNI ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: UnidadeRemota
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "Unidade remota é um dispositivo usado para amplificar o sinal de uma estação base."
        es: "La unidad remota es un dispositivo utilizado para amplificar la señal de una estación base."
        en: "Remote unit is a device used to amplify the signal of a base station."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceREMOTEUNIT ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Servidor.GPRS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "O nó de suporte gprs de serviço (sgsn) é um componente da rede principal gprs."
        es: "El nodo de soporte gprs de servicio (sgsn) es un componente de la red central gprs."
        en: "The service gprs support node (sgsn) is a component of the gprs core network."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceSERVICE_GPRS_S ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Servidor.Assinante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Telecom
        Niv3: Elementos.de.Telecom
        Niv4: Elemento.Telecom.Móvil
      Definição:
        pt: "É um banco de dados responsável pelo gerenciamento de assinantes móveis."
        es: "Es una base de datos encargada de gestionar los suscriptores móviles."
        en: "It is a database responsible for managing mobile subscribers."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices ]"
        classe.ifc: "[ IfcMobileTelecommunicationsApplianceSUBSCRIBERSERV ]"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Luz.Aletas
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Aletas"
        es: "Luminaria de Aletas"
        en: "Fin Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Antiofuscamento 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Antiofuscamento "
        es: "Luminaria Antirreflejo"
        en: "Anti-glare luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Arandela
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária Arandela"
        es: "Luminaria de Pared"
        en: "Wall Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Baliza
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária Balizadora"
        es: "Luminaria de Baliza"
        en: "Beacon Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Difusa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Luz Difusa"
        es: "Luminaria de Luz Difusa"
        en: "Diffused Light Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Embutida.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária Embutida Fixa"
        es: "Luminaria Empotrada Fija"
        en: "Fixed recessed luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Embutida.Orientável
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária Embutida Orientável"
        es: "Luminaria Empotrada Ajustable"
        en: "Adjustable recessed luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Externa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Exteriores Domésticos como pátios e jardins"
        es: "Luminaria de Exteriores Domésticos como patios y jardines"
        en: "Outdoor Garden Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Externa.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Exteriores Urbanos como postes de luz em ruas e avenidas"
        es: "Luminaria de Exteriores Urbanos como postes de luz en calles y avenidas"
        en: "Outdoor Urban Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Feixe.Amplo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Paredes de Feixe Amplo tipo Wall Washer"
        es: "Luminaria de Pared de Haz Ancho tipo Wall Washer"
        en: "Wide Beam Wall Washer Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Gôndola
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Gôndolas"
        es: "Luminaria de Góndola"
        en: "Gondola Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Grande.Altura
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Grandes Alturas tipo High Bay"
        es: "Luminaria de Altura tipo High Bay"
        en: "High Bay Type Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Hermética
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária Hermética"
        es: "Luminaria Hermética"
        en: "Hermetic Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.LEDFita
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de LEDFita"
        es: "Luminaria de LED Cinta"
        en: "LED Lamp Tape"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLampLED ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.LEDTubular
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de LEDTubular"
        es: "Luminaria de LED Tubular"
        en: "Tubular LED Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLampLED ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.TuboFluorescente
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Tubular Fluorescente"
        es: "Luminaria Tubular Fluorescente"
        en: "Tubular Fluorescent Light"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Linear
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Linear"
        es: "Luminaria Lineal"
        en: "Linear Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Painel"
        es: "Luminaria Panel"
        en: "Panel Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Pendente
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária Pendente"
        es: "Luminaria colgante"
        en: "Pendant Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Plafon
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Plafon"
        es: "Luminaria Plafón"
        en: "Ceiling Light Fixture"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Sensorizada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Automação com Sensor"
        es: "Luminaria de automatización con Sensor"
        en: "Automation luminaire with sensor"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Spot
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Spot"
        es: "Luminaria de Foco"
        en: "Spotlight Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixturePOINTSOURCE ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Luz.Trilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Luminária
      Definição:
        pt: "Luminária de Trilho"
        es: "Luminaire de Pista"
        en: "Track Luminaire"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLamp : IfcLightFixture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Acessório.Luz
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Acessório.Iluminação
      Definição:
        pt: "Acessórios de Luminitécnica"
        es: "Accesorio de Luminitécnica"
        en: "Luminaire Accessory Fixture"
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Ponto.Iluminado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Analítico.de.Luz
      Definição:
        pt: "Ponto de iluminação analizado"
        es: "Punto de iluminación analizado"
        en: "Analitical Point of Light"

    - Classe: Linha.Iluminada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Analítico.de.Luz
      Definição:
        pt: "Faixa de iluminação analizada"
        es: "Faja de iluminación analizada"
        en: "Analitical Track of Light"

    - Classe: Area.Iluminada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Luminotécnica
        Niv3: Elementos.de.Iluminação
        Niv4: Elemento.Analítico.de.Luz
      Definição:
        pt: "Área de iluminação analizada"
        es: "Área de iluminación analizada"
        en: "Analitical Area of Light"

    - Classe: Elétrica.AT
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Tensão.Alta
      Definição:
        pt: "Instalação elétrica de alta tensão (AT), com tensão acima de 50 kV."
        es: "Instalación eléctrica de alta tensión (HV), con voltaje superior a 50 kV."
        en: "High voltage (HV) electrical installation, with voltage above 50 kV."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Elétrica.MT
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Tensão.Média
      Definição:
        pt: "Instalação elétrica de média tensão (MT), com tensão nominal geralmente entre 13,8 kV e 34,5 kV. Presente em indústria ou em subestações."
        es: "Instalación eléctrica de media tensión (MV), con tensión nominal generalmente entre 13,8 kV y 34,5 kV. Presente en la industria o en subestaciones."
        en: "Medium voltage (MV) electrical installation, with nominal voltage generally between 13.8 kV and 34.5 kV. Present in industry or substations."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Elétrica.BT
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Tensão.Baixa
      Definição:
        pt: "Instalação elétrica de baixa tensão (BT), com tensão nominal igual ou inferior a 1 kV."
        es: "Instalación eléctrica de bajo voltaje (LV), con una tensión nominal igual o inferior a 1 kV."
        en: "Low voltage (LV) electrical installation, with a rated voltage equal to or less than 1 kV."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Conexão.de.Entrada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Circuitos.de.Elétrica
      Definição:
        pt: "Circuito de Entrada de ligação à rede urbana de energia."
        es: "Circuito de entrada conectado a la red eléctrica urbana."
        en: "Input circuit connecting to the urban power grid."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Circuito.Condomínio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Circuitos.de.Elétrica
      Definição:
        pt: "Circuito distribuidor do condomínio."
        es: "Circuito de distribución de condominios."
        en: "Condominium distribution circuit."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Circuito.Unidade
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Circuitos.de.Elétrica
      Definição:
        pt: "Circuito distribuidor de unidade residencial."
        es: "Circuito de distribución de la unidad residencial."
        en: "Distribution circuit of residential unit."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Ponto.de.Luz
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Pontos.de.Elétrica
      Definição:
        pt: "Circuito de iluminação de uma unidade residencial ou comercial."
        es: "Circuito de iluminación de una unidad residencial o comercial."
        en: "Lighting circuit of a residential or commercial unit."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"

    - Classe: Tomada.TUE
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Pontos.de.Elétrica
      Definição:
        pt: "Circuito de tomadas de uso específico (Chuveiros, Ar condicionado, etc) de uma unidade residencial ou comercial."
        es: "Circuito de enchufes para uso específico (duchas, aire acondicionado, etc.) de una unidad residencial o comercial."
        en: "Circuit of sockets for specific use (showers, air conditioning, etc.) of a residential or commercial unit."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

    - Classe: Tomada.TUG
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Elétrica
        Niv3: Tensões.Elétricas
        Niv4: Pontos.de.Elétrica
      Definição:
        pt: "Circuito de tomadas de uso geral (aparelhos domésticos) de uma unidade residencial ou comercial."
        es: "Circuito para enchufes de uso general (electrodomésticos) de una unidad residencial o comercial."
        en: "Circuit for general-purpose outlets (household appliances) of a residential or commercial unit."
      Elementos:
        categoria.revit: "[ OST_SwitchSystem ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: Projeto_A
        classe: Projeto
        Fatos:
          descrição: "Informações gerais do Projeto A"

    - Indivíduo:
        nome: Conexão_Rede
        classe: Conexão.de.Entrada
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Indivíduo de circuito de entrada da rede urbana do Projeto A"
          código: "RED-01"
          tema: "Projeto de instalação de elétrica"
          subtema: "Circuitos elétricos"

    - Indivíduo:
        nome: Projeto_TEL
        classe: De.Telecom
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Informações contidas no Projeto de Telecom do Projeto A"

    - Indivíduo:
        nome: Projeto_ENE
        classe: De.Energia
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Informações contidas no Projeto de Energia Elétrica do Projeto A"
          tema: "Projeto de instalação de elétrica"

    - Indivíduo:
        nome: Projeto_LUZ
        classe: De.Luminotécnica
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Informações contidas no Projeto de Luminotécnica do Projeto A"

    - Indivíduo:
        nome: Projeto_MOT
        classe: De.Energia
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Informações contidas no Projeto de Força Motriz do Projeto A"

    - Indivíduo:
        nome: Circuito_CC
        classe: Circuito.Condomínio
        Fatos:
          é.conectado.a: "Conexão_Rede"
          descrição: "Indivíduo de circuito de condomínio"
          código: "QDG-01"
          tema: "Projeto de instalação de elétrica"
          subtema: "Circuitos elétricos"

    - Indivíduo:
        nome: Circuito_U01
        classe: Circuito.Unidade
        Fatos:
          é.conectado.a: "Circuito_CC"
          descrição: "Indivíduo de circuito de unidade residencial"
          código: "QTG-01"
          tema: "Projeto de instalação de elétrica"
          subtema: "Circuitos elétricos"

    - Indivíduo:
        nome: Sis_Luz_01
        classe: Circuito.Luz.Geral
        Fatos:
          é.dentro.de: "Projeto_LUZ"
          descrição: "Circuito de iluminação 1"
          categoria.revit: "[ OST_SwitchSystem ]"
          classe.ifc: "[ IfcDistributionSystemLIGHTING ]"

    - Indivíduo:
        nome: Sis_Luz_02
        classe: Circuito.Luz.Geral
        Fatos:
          é.dentro.de: "Projeto_LUZ"
          descrição: "Circuito de iluminação 2"
          categoria.revit: "[ OST_SwitchSystem ]"
          classe.ifc: "[ IfcDistributionSystemLIGHTING ]"

    - Indivíduo:
        nome: Tug_111233
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111234
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111235
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111236
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111237
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111238
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111239
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Tug_111240
        classe: Tomada.TUG
        Fatos:
          é.conectada.a: "Circuito_U01"
          corrente.de.operação: "10"
          tensão.de.operação: "127"
          potência.de.operação: "100"
          descrição: "Tomada elétrica do circuito U01: 10 Amperes, 127 Volts ,100 Watts"
          modelo: "Modelo de tomada"
          quem.fabricou: "Nome do fabricante"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_ElectricalConnector : OST_ElectricalFixtures ]"
          classe.ifc: "[ IfcOutlet ]"
          código.abnt: "[ 3E.26 ]"
          tema: "Projeto de instalação de elétrica"
          subtema: "Tomadas"

    - Indivíduo:
        nome: Lumi_Escada
        classe: Circuito.Luz.Geral
        Fatos:
          é.pertencente.a: "Sis_Luz_01"
          descrição: "Iluminação da Escada de acesso"
          categoria.revit: "[ OST_SwitchSystem ]"
          classe.ifc: "[ IfcDistributionSystemLIGHTING ]"

    - Indivíduo:
        nome: Lumi_Sala_A
        classe: Circuito.Luz.Geral
        Fatos:
          é.pertencente.a: "Sis_Luz_02"
          descrição: "Iluminação da Sala de recepção"
          categoria.revit: "[ OST_SwitchSystem ]"
          classe.ifc: "[ IfcDistributionSystemLIGHTING ]"

    - Indivíduo:
        nome: Lum_111233
        classe: Luz.Arandela
        Fatos:
          é.dentro.de: "Lumi_Sala_A"
          descrição: "Indivíduo Luminária arandela, ideal para criar efeitos de luz decorativos em ambientes residenciais, hotéis, bares e restaurantes."
          modelo: "AR93-S"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          tema: "Iluminação artificial"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_111234
        classe: Luz.Arandela
        Fatos:
          é.dentro.de: "Lumi_Sala_A"
          descrição: "Indivíduo Luminária arandela, ideal para criar efeitos de luz decorativos em ambientes residenciais, hotéis, bares e restaurantes."
          modelo: "AR93-S"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_111235
        classe: Luz.Arandela
        Fatos:
          é.dentro.de: "Lumi_Sala_A"
          descrição: "Indivíduo Luminária arandela, ideal para criar efeitos de luz decorativos em ambientes residenciais, hotéis, bares e restaurantes."
          modelo: "AR93-S"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_111236
        classe: Luz.Arandela
        Fatos:
          é.dentro.de: "Lumi_Sala_A"
          descrição: "Indivíduo Luminária arandela, ideal para criar efeitos de luz decorativos em ambientes residenciais, hotéis, bares e restaurantes."
          modelo: "AR93-S"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_333324
        classe: Luz.Baliza
        Fatos:
          é.dentro.de: "Lumi_Escada"
          descrição: "Indivíduo Luminária Balizadora LED de embutir com IP65. Ideal para criar efeitos de luz e demarcar caminhos, escadas, corredores, muros e fachadas."
          modelo: "BZ48-E"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_333325
        classe: Luz.Baliza
        Fatos:
          é.dentro.de: "Lumi_Escada"
          descrição: "Indivíduo Luminária Balizadora LED de embutir com IP65. Ideal para criar efeitos de luz e demarcar caminhos, escadas, corredores, muros e fachadas."
          modelo: "BZ48-E"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_333326
        classe: Luz.Baliza
        Fatos:
          é.dentro.de: "Lumi_Escada"
          descrição: "Indivíduo Luminária Balizadora LED de embutir com IP65. Ideal para criar efeitos de luz e demarcar caminhos, escadas, corredores, muros e fachadas."
          modelo: "BZ48-E"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

    - Indivíduo:
        nome: Lum_333327
        classe: Luz.Baliza
        Fatos:
          é.dentro.de: "Lumi_Escada"
          descrição: "Indivíduo Luminária Balizadora LED de embutir com IP65. Ideal para criar efeitos de luz e demarcar caminhos, escadas, corredores, muros e fachadas."
          modelo: "BZ48-E"
          quem.fabricou: "Lumicenter Lighting"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_LightingDevices ]"
          classe.ifc: "[ IfcLamp ]"
          código.abnt: "[ 3E.28.02 ]"
          subtema: "Luminárias"

---
