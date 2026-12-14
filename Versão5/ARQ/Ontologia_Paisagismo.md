---
type: Paisagismo
título: Arquivo de consulta do tema Paisagismo
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 14/12/2026 11:15:39
---
```yaml

Ontologia:
  Informação:
          DataHora: "14/12/2026 11:11:46"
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
        Niv2: Especificações
        Niv3: IDS
        Niv4: Raizes
      Definição:
        pt: "Declara a Raiz do arquivo IDS."
        es: "Declara la raíz del archivo IDS."
        en: "Declare the Root of the IDS file."

    - Classe: Meta.Título
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para titular o IDS."
        es: "Declara un metadato para titular el IDS."
        en: "Declare a metadata to title the IDS."

    - Classe: Meta.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para versionar o IDS."
        es: "Declara un metadato para versionar el IDS."
        en: "Declare a metadata to version the IDS."

    - Classe: Meta.Autor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar o autor do IDS."
        es: "Declara un metadato para identificar al autor del IDS."
        en: "Declare a metadata to identify the author of the IDS."

    - Classe: Meta.Data
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar a data de criação do IDS."
        es: "Declara un metadato para identificar la fecha de creación del IDS."
        en: "Declare a metadata to identify the date of creation of the IDS."

    - Classe: Meta.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para descrever o conteúdo do IDS."
        es: "Declara metadatos para describir el contenido del IDS."
        en: "Declare metadata to describe the contents of the IDS."

    - Classe: Especificações
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura da seção principal com todas as especificações."
        es: "Declara la apertura de la sección principal con todas las especificaciones."
        en: "Declare the opening of the main section with all the specifications."

    - Classe: Específica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura de uma seção de especificação individualizada. "
        es: "Declara la apertura de una sección de especificaciones individualizada."
        en: "Declare the opening of an individualized specification section."

    - Classe: Específico.Ifc.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Id
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a identificação individual do objeto específico."
        es: "Declara la identificación individual del objeto específico."
        en: "Declare the individual identification of the specific object."

    - Classe: Específico.Máximo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de máximo do requisito."
        es: "Declara un valor máximo del requisito."
        en: "Declare a maximum value of the requirement."

    - Classe: Específico.Mínimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de mínimo aceitável do requisito."
        es: "Declara un valor mínimo aceptable del requisito."
        en: "Declare a minimum acceptable value of the requirement."

    - Classe: IDS.Faceta.Atributo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por atributos nativos do IFC (ex.: Name, Description, Tag)."
        es: "Declara una faceta de filtrado por atributos nativos del IFC (por ejemplo, Nombre, Descripción, Etiqueta)."
        en: "Declare a filtering facet by native IFC attributes (e.g., Name, Description, Tag)."

    - Classe: IDS.Faceta.Classificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por código de classificação atribuído (ex.: UniClass, OmniClass)."
        es: "Declara una faceta de filtrado mediante código de ordenación asignado (por ejemplo, UniClass, OmniClass)."
        en: "Declare a filtering facet by assigned sort code (e.g., UniClass, OmniClass)."

    - Classe: IDS.Faceta.Entidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por classe IFC e tipo predefinido (ex.: IfcWall, IfcDoor, IfcPipeSegment)."
        es: "Declara una faceta de filtrado por clase IFC y tipo predeterminado (por ejemplo, IfcWall, IfcDoor, IfcPipeSegment)."
        en: "Declare a filtering facet by IFC class and default type (e.g., IfcWall, IfcDoor, IfcPipeSegment)."

    - Classe: IDS.Faceta.Material
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos associados a um determinado material."
        es: "Declara una faceta de filtro por elementos asociados a un material particular."
        en: "Declare a filter facet by elements associated with a particular material."

    - Classe: IDS.Faceta.Parte.de
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos agregados ou localização (ex.: elementos contidos num determinado piso IfcBuildingStorey)."
        es: "Declara una faceta de filtrado por elementos agregados o ubicación (por ejemplo, elementos contenidos en un piso IfcBuildingStorey dado)."
        en: "Declare a filtering facet by aggregated elements or location (e.g., elements contained in a given IfcBuildingStorey floor)."

    - Classe: IDS.Faceta.Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos que possuam uma propriedade ou valor específico."
        es: "Declara una faceta de filtrado por elementos que tienen una propiedad o valor específico."
        en: "Declare a filtering facet by elements that have a specific property or value."

    - Classe: IDS.Necessário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara a necessidade do requisito (obrigatório, opcional ou proibido)."
        es: "Declara la necesidad del requisito (obligatorio, opcional o prohibido)."
        en: "Declare the need for the requirement (mandatory, optional, or prohibited)."

    - Classe: IDS.Válido
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara o requisito que pode ser válidado."
        es: "Declara el requisito que puede ser validado como correcto."
        en: "Declare the requirement that can be validated as correct."

    - Classe: IDS.Propriedade.Set
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara o conjunto Pset ao qual a propriedades pertence."
        es: "Declara el conjunto Pset al que pertenece la propiedad."
        en: "Declare the Pset set to which the property belongs."

    - Classe: IDS.Propriedade.Dado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara tipo de dado da propriedade (Inteiro, Booleano, Real, Ângulo, etc)."
        es: "Declara el tipo de dato de la propiedad (Entero, Booleano, Real, Ángulo, etc.)."
        en: "Declare the property's data type (Integer, Boolean, Real, Angle, etc)."

    - Classe: IDS.Propriedade.Valor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara o valor concreto da propriedade."
        es: "Declara el valor concreto de la propiedad."
        en: "Declare the concrete value of the property."

    - Classe: Pset
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto de propriedades Pset de IFC."
        es: "Declara un conjunto de propiedades IFC Pset."
        en: "Declare a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declare a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declare an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declare the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declare the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declare the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declare the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declare the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declare a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declare a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declare a modifiable or dynamic value with Regex"

    - Classe: Valor.Padronizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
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

    - Classe: Requer.Dimensão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Formais
        Niv4: Especificação.Dimensional
      Definição:
        pt: "Declara especificações dimensionais dos elementos."
        es: "Declara especificaciones dimensionales de los elementos."
        en: "Declare dimensional specifications of the elements."

    - Classe: Requer.Sítio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Situação."
        es: "Declara las especificaciones del sitio."
        en: "Declare Site Specifications."

    - Classe: Requer.Edifício
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações gerais para o Edifício"
        es: "Declara las especificaciones de construcción"
        en: "Declare Building Specifications"

    - Classe: Requer.Bloco
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Bloco."
        es: "Declara las especificaciones del bloque."
        en: "Declare Block specifications."

    - Classe: Requer.Zona
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Zona."
        es: "Declara las especificaciones de la zona."
        en: "Declare Zone specifications."
      Elementos:
        categoria.revit: "[ OST_MEPZone ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Requer.Andar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações gerais para o Andar."
        es: "Declara las especificaciones del suelo."
        en: "Declare Floor specifications."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Requer.Ambiente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Ambiente."
        es: "Declara las especificaciones de los espacios."
        en: "Declare Environment specifications."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Requer.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Alvenarias
      Definição:
        pt: "Declara especificações de Paredes."
        es: "Declara las especificaciones de los muros."
        en: "Declare the specifications of the walls."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Requer.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Esquadrias
      Definição:
        pt: "Declara especificações de Portas."
        es: "Declara las especificaciones de las puertas."
        en: "Declare the specifications of the doors."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Requer.Janela
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Esquadrias
      Definição:
        pt: "Declara especificações de Janelas."
        es: "Declara las especificaciones de las ventanas."
        en: "Declare the specifications of the windows."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Requer.Material
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Material
      Definição:
        pt: "Declara especificações de Materiais."
        es: "Declara las especificaciones de materiales."
        en: "Declare material specifications."
      Elementos:
        categoria.revit: "[ OST_Materials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Requer.Térmica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Térmicas
      Definição:
        pt: "Declara especificações relativas a eficiência térmica."
        es: "Declara especificaciones de eficiencia térmica."
        en: "Declare specifications for thermal efficiency."

    - Classe: Requer.Acústica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Acústicas
      Definição:
        pt: "Declara especificações relativas a eficiência acústica."
        es: "Declara especificaciones relacionadas con la eficiencia acústica."
        en: "Declare specifications relating to acoustic efficiency."

    - Classe: Requer.Resistência
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Estrutural
      Definição:
        pt: "Declara especificações estruturais dos elementos."
        es: "Declara las especificaciones estructurales de los elementos."
        en: "Declare structural specifications of the elements."

    - Classe: Requer.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Bombeiros
      Definição:
        pt: "Declara especificações de combate a incêndio para atender ao Corpo de Bombeiros."
        es: "Declara especificaciones de extinción de incendios para satisfacer las necesidades del Departamento de Bomberos."
        en: "Declare fire-fighting specifications to meet the needs of the Fire Department."

    - Classe: Requer.Opcional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Alternativa
      Definição:
        pt: "Declara especificações de elementos opcionais do projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        es: "Declara especificaciones de elementos opcionales del proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        en: "Declare specifications for optional elements used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"

    - Classe: Requer.Material.Proibido
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Proibidas
        Niv4: Especificação.Proibidos
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: Requer.NãoUsar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Proibidas
        Niv4: Especificação.Proibidos
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: BIMBR.Requer
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Código
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um código catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un código catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Code in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Aplicar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é uma condicção de aplicação do requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es una condición para aplicar el requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a condition for applying the requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Anexo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Anexo catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Anexo catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Annex cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Fase
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é uma Fase catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una fase catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Phase cataloged in the definition of the National BIM BR Strategy."
      Códigos:
        código.abnt: "[ 1F ]"

    - Classe: BIMBR.Modificador
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Modificador catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un modificador catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Modifier cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Objeto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Objeto catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Objeto catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Object cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Regime
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Regime catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un régimen catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Regime cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Transição
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é uma Transição catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una transición catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Transition cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Uso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Uso BIM catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Uso BIM catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a BIM Use cataloged in the definition of the National BIM BR Strategy."

    - Classe: Árvore
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta lenhosa de grande porte, com tronco único e copa elevada. Altura superior a 5 m, raiz profunda, usadas em arborização urbana. Fazem fotossíntese. Para o Serviço Florestal Brasileiro é um Hábito do indivíduo definido no Inventário Florestal Nacional."
        es: "Planta leñosa grande, con un solo tronco y copa elevada. Altura superior a 5 m, raíz profunda, utilizada en forestación urbana. Realizan la fotosíntesis. Para el Servicio Forestal Brasileño, es un hábito del individuo definido en el Inventario Forestal Nacional."
        en: "Large woody plant, with a single trunk and elevated crown. Height greater than 5 m, deep root, used in urban afforestation. They photosynthesize. For the Brazilian Forest Service, it is a habit of the individual defined in the National Forest Inventory."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Arbusto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta lenhosa de pequeno a médio porte, com vários caules desde a base. Altura entre 1 e 5 m, copa densa, ideal para cercas vivas e bordaduras. Fazem fotossíntese. Para o Serviço Florestal Brasileiro é um Hábito do indivíduo patrimonializado como planta."
        es: "Planta leñosa de tamaño pequeño a mediano, con varios tallos desde la base. Altura entre 1 y 5 m, dosel denso, ideal para setos y bordes. Realizan la fotosíntesis. Para el Servicio Forestal Brasileño, es un hábito del individuo patrimonializado como planta."
        en: "Small to medium-sized woody plant, with several stems from the base. Height between 1 and 5 m, dense canopy, ideal for hedges and borders. They photosynthesize. For the Brazilian Forest Service, it is a habit of the patrimonialized individual as a plant."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Subarbusto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta que combina características de arbustos e herbáceas. Geralmente com altura inferior a 1 metro. Possui base lenhosa (como um arbusto), mas seus ramos superiores são mais frágeis e podem ser herbáceos. Muitas espécies são perenes, mas os ramos mais altos podem morrer e se renovar periodicamente. Alguns exemplos de subarbustos são a Lavanda e o tomilho. "
        es: "Planta que combina características de arbustos y plantas herbáceas. Normalmente con una altura inferior a 1 metro. Tiene una base leñosa (como un arbusto), pero sus ramas superiores son más frágiles y pueden ser herbáceas. Muchas especies son perennes, pero las ramas más altas pueden morir y renovarse periódicamente. Ejemplos: lavanda, tomillo y romero."
        en: "Plant that combines characteristics of shrubs and herbaceous plants. Usually with a height of less than 1 meter. It has a woody base (like a shrub), but its upper branches are more fragile and can be herbaceous. Many species are perennials, but the taller branches can die and periodically renew themselves. Some examples of subshrubs are Lavender and Thyme."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Arbóreo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta cujo crescimento pode ser conduzido para se transformar em árvore, arbusto ou trepadeira. Fazem fotossíntese."
        es: "Una planta cuyo crecimiento puede convertirse en un árbol, arbusto o enredadera. Realizan la fotosíntesis."
        en: "A plant whose growth can be led to become a tree, shrub or vine. They photosynthesize."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Trepadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta que cresce apoiando-se em estruturas ou outras plantas. Usam gavinhas, raízes ou espinhos para se fixar. Com caules flexíveis são plantadas para cobrir pérgolas, muros e cercas. Fazem fotossíntese."
        es: "Una planta que crece apoyándose en estructuras u otras plantas. Usan zarcillos, raíces o espinas para adherirse. Con tallos flexibles se plantan para cubrir pérgolas, paredes y cercas. Realizan la fotosíntesis."
        en: "A plant that grows by leaning on structures or other plants. They use tendrils, roots or thorns to attach themselves. With flexible stems they are planted to cover pergolas, walls and fences. They photosynthesize."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Palmeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta com estirpe (estrutura de sustentação) de grande variedade morfológica. Fazem fotossíntese. Para o Serviço Florestal Brasileiro é um Hábito do indivíduo definido no Inventário Florestal Nacional."
        es: "Planta con cepa (estructura de soporte) de gran variedad morfológica. Realizan la fotosíntesis. Para el Servicio Forestal Brasileño, es un hábito del individuo definido en el Inventario Forestal Nacional."
        en: "Plant with strain (support structure) of great morphological variety. They photosynthesize. For the Brazilian Forest Service, it is a habit of the individual defined in the National Forest Inventory."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Herbácea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta de caule macio, não lenhoso, geralmente de ciclo curto, com altura baixa, são produtoras de alimentos, ornamental ou medicinal."
        es: "Planta de tallo blando, no leñosa, generalmente de ciclo corto, con poca altura, son productoras de alimentos, ornamentales o medicinales."
        en: "Plant with a soft stem, non-woody, usually short-cycle, with low height, they are food producers, ornamental or medicinal."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Gramínea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta geralmente herbácea, com folhas estreitas, caules ocos e flores agrupadas em espiguetas."
        es: "Plantas generalmente herbáceas, con hojas estrechas, tallos huecos y flores agrupadas en espiguillas."
        en: "Usually herbaceous plant, with narrow leaves, hollow stems and flowers grouped in spikelets."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Rasteira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Termo genérico para plantas cultivadas. Pode incluir herbáceas, arbustos ou trepadeiras, tem uso ornamental. Fazem fotossíntese."
        es: "Término genérico para plantas cultivadas. Puede incluir plantas herbáceas, arbustos o enredaderas, tiene uso ornamental. Realizan la fotosíntesis."
        en: "Generic term for cultivated plants. It can include herbaceous plants, shrubs or vines, it has ornamental use. They photosynthesize."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Bambu
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta tipo gramínea lenhosa. Com caule cilíndrico e oco chamado de colmo segmentado por nós. Pode atingir até 30 metros de altura. Folhas alongadas, verdes e resistentes. Rizomatoso, permitindo propagação subterrânea. Usado em cnstrução civil, artesanato, alimentação (brotos), papel, fibras têxteis e ornamentação. Para o Serviço Florestal Brasileiro é um Hábito do indivíduo definido no Inventário Florestal Nacional."
        es: "Planta leñosa tipo hierba. con un tallo cilíndrico y hueco llamado tallo segmentado por nosotros. Puede alcanzar hasta 30 metros de altura. Hojas alargadas, verdes y resistentes. Rizomatoso, lo que permite la propagación subterránea. Utilizado en construcción civil, artesanía, alimentos (brotes), papel, fibras textiles y ornamentación. Para el Servicio Forestal Brasileño, es un hábito del individuo definido en el Inventario Forestal Nacional."
        en: "Woody grass-type plant. with a cylindrical, hollow stem called a segmented stem by us. It can reach up to 30 meters in height. Elongated, green and resistant leaves. Rhizomatous, allowing underground propagation. Used in civil construction, crafts, food (sprouts), paper, textile fibers and ornamentation. For the Brazilian Forest Service, it is a habit of the individual defined in the National Forest Inventory."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Liana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta tipo trepadeira lenhosa. Germina no solo e cresce apoiando-se em outras plantas para alcançar luz no dossel das florestas. Caule flexível capaz de se deformar sem quebrar. Usa gavinhas, raízes grampiformes ou terminações adesivas para escalar. Conecta copas de árvores, serve de caminho para animais, aumenta a diversidade florística. Usadas para fazer cordas, artesanato, medicina tradicional anti-inflamatório, antirreumático. Para o Serviço Florestal Brasileiro é um Hábito do indivíduo definido no Inventário Florestal Nacional."
        es: "Planta trepadora leñosa. Germina en el suelo y crece apoyándose en otras plantas para alcanzar la luz en el dosel del bosque. Vástago flexible capaz de deformarse sin romperse. Use zarcillos, raíces grapadas o terminaciones adhesivas para trepar. Conecta las copas de los árboles, sirve como camino para los animales, aumenta la diversidad florística. Se utiliza para hacer cuerdas, artesanías, medicina tradicional antiinflamatoria, antirreumática. Para el Servicio Forestal Brasileño, es un hábito del individuo definido en el Inventario Forestal Nacional."
        en: "Woody climbing plant. It germinates in the soil and grows by leaning on other plants to reach light in the forest canopy. Flexible stem capable of deforming without breaking. Use tendrils, staple roots, or adhesive endings to climb. It connects tree canopies, serves as a path for animals, increases floristic diversity. Used to make ropes, handicrafts, traditional anti-inflammatory, antirheumatic medicine. For the Brazilian Forest Service, it is a habit of the individual defined in the National Forest Inventory."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Cacto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Planta arbustiva ou subarbustiva. Com caule carnoso, fotossintético que armazena água. Pode ter forma globosa, colunar ou em raquete. Folhas modificadas em espinhos, que protegem e reduzem evaporação. Raiz superficial e extensa, absorve rapidamente água após chuvas. Tem aréolas que são estruturas exclusivas dos cactos, de onde surgem espinhos, flores e brotos. Flores grandes, vistosas, hermafroditas, com cores variadas. Metabolismo CAM (fazem fotossíntese noturna), espinhos, armazenamento de água. Muito usados para ornamentação, alimentação (figo da índia), forragem, medicina popular. Para o Serviço Florestal Brasileiro é um Hábito do indivíduo definido no Inventário Florestal Nacional."
        es: "Planta arbustiva o subarbustiva. Con un tallo carnoso y fotosintético que almacena agua. Puede ser globosa, columnar o en forma de raqueta. Hojas modificadas en espinas, que protegen y reducen la evaporación. Raíz poco profunda y extensa, absorbe agua rápidamente después de las lluvias. Tiene areolas que son estructuras exclusivas de los cactus, de las que emergen espinas, flores y brotes. Flores grandes, vistosas, hermafroditas, con colores variados. Metabolismo CAM (fotosíntesis nocturna), espinas, almacenamiento de agua. Ampliamente utilizado para ornamentación, alimentación (por ejemplo, tuna), forraje, medicina popular. Para el Servicio Forestal Brasileño, es un hábito del individuo definido en el Inventario Forestal Nacional."
        en: "Shrubby or subshrub plant. With a fleshy, photosynthetic stem that stores water. It can be globose, columnar or racket shaped. Leaves modified into thorns, which protect and reduce evaporation. Shallow and extensive root, absorbs water quickly after rains. It has areoles that are structures exclusive to cacti, from which thorns, flowers and shoots emerge. Large, showy, hermaphroditic flowers, with varied colors. CAM metabolism (do nocturnal photosynthesis), spines, water storage. Widely used for ornamentation, food (prickly pear), fodder, folk medicine. For the Brazilian Forest Service, it is a habit of the individual defined in the National Forest Inventory."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Flor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Flora
      Definição:
        pt: "Termo genérico para plantas cultivadas ou para partes de uma planta. Pode incluir herbáceas, arbustos ou trepadeiras, tem uso ornamental. Fazem fotossíntese."
        es: "Un término genérico para plantas cultivadas o para partes de una planta. Puede incluir plantas herbáceas, arbustos o enredaderas, tiene uso ornamental. Realizan la fotosíntesis."
        en: "A generic term for cultivated plants or for parts of a plant. It can include herbaceous plants, shrubs or vines, it has ornamental use. They photosynthesize."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Fungo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Reinos.Naturais
        Niv3: Reino.Vegetal
        Niv4: Fungos
      Definição:
        pt: "Fungos não fazem fotossíntese e obtêm energia por decomposição."
        es: "Los hongos no realizan la fotosíntesis y obtienen energía por descomposición."
        en: "Fungi do not photosynthesize and obtain energy by decomposition."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Família.Botânica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Divisão.Botânica
        Niv3: Classe.Botânica
        Niv4: Ordem.Botânica
      Definição:
        pt: "Família botânica."
        es: "Familia botánica."
        en: "Botanical family."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Conservação.Animal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ecológicos
        Niv3: Ecossistemas
        Niv4: Conservação
      Definição:
        pt: "Sistema de conservação da fauna."
        es: "Sistema de conservación de la fauna"
        en: "Fauna conservation system."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Conservação.Vegetal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ecológicos
        Niv3: Ecossistemas
        Niv4: Conservação
      Definição:
        pt: "Sistema de conservação da flora."
        es: "Sistema de conservación de la flora"
        en: "Flora conservation system."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Conservação.Mineral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ecológicos
        Niv3: Ecossistemas
        Niv4: Conservação
      Definição:
        pt: "Sistema de conservação mineira."
        es: "Sistema de conservación de minerales"
        en: "Mining conservation system."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Conservação.Solos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ecológicos
        Niv3: Ecossistemas
        Niv4: Conservação
      Definição:
        pt: "Sistema de conservação dos solos."
        es: "Sistema de conservación de los suelos"
        en: "Soil conservation system."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.02.02 ]"

    - Classe: Crédito.de.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ecológicos
        Niv3: Ecossistemas
        Niv4: Captura.de.CO2
      Definição:
        pt: "Criado em 1997 no Protocolo de Kyoto como parte dos mecanismos de flexibilização para ajudar países a cumprir metas de redução de emissões. Unidade: Cada crédito equivale a 1 tonelada de Dióxido de Carbono não emitida ou removida da atmosfera."
        es: "Creado en 1997 en el Protocolo de Kioto como parte de los mecanismos de flexibilidad para ayudar a los países a cumplir con los objetivos de reducción de emisiones. Unidad: Cada crédito equivale a 1 tonelada de dióxido de carbono no emitido o eliminado de la atmósfera."
        en: "Created in 1997 in the Kyoto Protocol as part of the flexibility mechanisms to help countries meet emission reduction targets. Unit: Each credit is equivalent to 1 ton of Carbon Dioxide not emitted or removed from the atmosphere."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Certificado.de.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ecológicos
        Niv3: Ecossistemas
        Niv4: Captura.de.CO2
      Definição:
        pt: "Títulos ou certificados emitidos por entidades que certifiquem a redução de emissões como Verra (VCS – Verified Carbon Standard), Gold Standard, Climate Action Reserve, American Carbon Registry, INCCarbono (Instituto Nacional de Certificação de Carbono) ou o BNDES."
        es: "Bonos o certificados emitidos por entidades que certifican la reducción de emisiones como Verra (VCS – Verified Carbon Standard), Gold Standard, Climate Action Reserve, American Carbon Registry, INCCarbono (National Institute of Carbon Certification) o BNDES."
        en: "Bonds or certificates issued by entities that certify the reduction of emissions such as Verra (VCS – Verified Carbon Standard), Gold Standard, Climate Action Reserve, American Carbon Registry, INCCarbono (National Institute of Carbon Certification) or BNDES."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Solo.Arenoso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Contexto.da.Paisagem
        Niv4: Tipos.de.Solo
      Definição:
        pt: "Característica do solo de plantio: solo arenoso muito drenante"
        es: "Característica del suelo de plantación: suelo arenoso muy drenante"
        en: "Planting soil characteristic: very draining sandy soil"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Solo.Argiloso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Contexto.da.Paisagem
        Niv4: Tipos.de.Solo
      Definição:
        pt: "Característica do solo de plantio: solo argiloso drenante equilibrado"
        es: "Característica del suelo de plantación: suelo arcilloso drenante equilibrado"
        en: "Planting soil characteristic: balanced draining clay soil"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Solo.Compacto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Contexto.da.Paisagem
        Niv4: Tipos.de.Solo
      Definição:
        pt: "Característica do solo de plantio: solo compacto pouco drenante"
        es: "Característica del suelo de siembra: suelo compacto con poco drenaje"
        en: "Planting soil characteristic: compact soil with little drainage"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E.02.12.03 ]"

    - Classe: Sol.Pleno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Contexto.da.Paisagem
        Niv4: Exposição.Solar
      Definição:
        pt: "Exposição das plantas com sol pleno: 6 ou mais horas diárias de sol"
        es: "Exposición de las plantas a pleno sol: 6 o más horas de sol al día"
        en: "Exposure of plants in full sun: 6 or more hours of sunshine per day"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sol.Parcial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Contexto.da.Paisagem
        Niv4: Exposição.Solar
      Definição:
        pt: "Exposição das plantas com sol parcial: entre 3 a 6 horas diárias de sol"
        es: "Exposición de las plantas al sol parcial: entre 3 y 6 horas de luz solar al día"
        en: "Exposure of plants in partial sun: between 3 and 6 hours of sunlight per day"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Em.Sombra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Contexto.da.Paisagem
        Niv4: Exposição.Solar
      Definição:
        pt: "Exposição das plantas com menos de 3 horas de sol"
        es: "Exposición de plantas con menos de 3 horas de sol"
        en: "Plant exposure with less than 3 hours of sun"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Água.Canal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Azuis
      Definição:
        pt: "Elemento de paisagístico urbano Azul como rios, lagos, canais, reservatórios, sistemas de drenagem sustentável: É uma canalização de água urbana."
        es: "Elemento de paisajismo urbano azul, como ríos, lagos, canales, embalses, sistemas de drenaje sostenibles: es un canal de agua urbano."
        en: "Blue urban landscape element such as rivers, lakes, canals, reservoirs, sustainable drainage systems: It is an urban water channel."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 ]"

    - Classe: Água.Corpo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Azuis
      Definição:
        pt: "Elemento de paisagístico urbano Azul como rios, lagos, canais, reservatórios, sistemas de drenagem sustentável: É um corpo de água urbana."
        es: "Elemento de paisajismo urbano azul, como ríos, lagos, canales, embalses, sistemas de drenaje sostenibles: es un cuerpo de agua urbano."
        en: "Blue urban landscape element such as rivers, lakes, canals, reservoirs, sustainable drainage systems: It is an urban water body."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 ]"

    - Classe: Água.Fonte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Azuis
      Definição:
        pt: "Elemento de paisagístico urbano Azul como rios, lagos, canais, reservatórios, sistemas de drenagem sustentável: É uma fonte ornamental."
        es: "Elemento de paisaje urbano azul como ríos, lagos, canales, embalses, sistemas de drenaje sostenibles: es una fuente ornamental."
        en: "Blue urban landscape element such as rivers, lakes, canals, reservoirs, sustainable drainage systems: It is an ornamental fountain."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 ]"

    - Classe: Planta.Arbusto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. É um arbusto."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en calles, tejados verdes. Es un arbusto."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. It is a shrub."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.02.12.04 : 3E.02.12.06 ]"

    - Classe: Planta.Árvore
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. É uma árvore."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en la calle, tejados verdes. Es un árbol."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. It's a tree."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.02.12.04 : 3E.02.12.06 ]"

    - Classe: Planta.Palmeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. É uma palmeira."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles callejeros, cubiertas verdes. Es una palmera."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. It's a palm tree."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.02.12.04 : 3E.02.12.06 ]"

    - Classe: Planta.Arboreo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. É um arbóreo."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en la calle, tejados verdes. Es una planta arbórea."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. It is an arboreal."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.02.12.04 : 3E.02.12.06 ]"

    - Classe: Planta.Forração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. Área coberta por gramados ou plantas para cobertura vegetal."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en calles, tejados verdes. Área cubierta por céspedes o plantas para cobertura vegetal."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. Area covered by lawns or plants for vegetation cover."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.02 : 3E.02.12.02 ]"

    - Classe: Planta.Trepadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. Área coberta de plantas trepadeiras."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en calles, cubiertas verdes. Zona cubierta de plantas trepadoras."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. Area covered with climbing plants."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.02 ]"

    - Classe: Planta.Ornamental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. Área coberta de plantas ornamentais."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en calles, tejados verdes. Superficie cubierta por plantas ornamentales."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. Area covered with ornamental plants."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting : OST_Walls ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.02 ]"

    - Classe: Granilha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Verdes
      Definição:
        pt: "Elemento de paisagismo urbano verde, associado a parques urbanos, corredores ecológicos, arborização de ruas, telhados verdes. Área coberta por pisos compostos de pedras e cascalhos."
        es: "Elemento de paisajismo urbano verde, asociado a parques urbanos, corredores ecológicos, plantación de árboles en calles, tejados verdes. Superficie cubierta por suelos compuestos por piedras y grava."
        en: "Element of green urban landscaping, associated with urban parks, ecological corridors, street trees, green roofs. Area covered by floors composed of stones and gravel."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.02 ]"

    - Classe: Pavimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Cinzas
      Definição:
        pt: "Elemento de paisagismo urbano cinza, associado à infraestrutura convencionais (pavimentação, calçamento, monumentos). É pavimeantação não vegetal."
        es: "Elemento de paisajismo urbano gris, asociado a infraestructuras convencionales (pavimentación, pavimentación, monumentos). Es pavimento no vegetal."
        en: "Gray urban landscaping element, associated with conventional infrastructure (paving, paving, monuments). It is non-vegetable paving."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.02 ]"

    - Classe: Calçamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Cinzas
      Definição:
        pt: "Elemento de paisagismo urbano cinza, associado à infraestrutura convencionais (pavimentação, calçamento, monumentos). É calçamento para circulação de pedestres."
        es: "Elemento de paisajismo urbano gris, asociado a infraestructuras convencionales (pavimentación, pavimentación, monumentos). Es pavimentación para la circulación peatonal."
        en: "Gray urban landscaping element, associated with conventional infrastructure (paving, paving, monuments). It is pavement for pedestrian circulation."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_Planting : OST_Floors ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.02 ]"

    - Classe: Monumento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Cinzas
      Definição:
        pt: "Elemento de paisagismo urbano cinza, associado à infraestrutura convencionais (pavimentação, calçamento, monumentos). É monumento urbano."
        es: "Elemento de paisajismo urbano gris, asociado a infraestructuras convencionales (pavimentación, pavimentación, monumentos). Es un monumento urbano."
        en: "Gray urban landscaping element, associated with conventional infrastructure (paving, paving, monuments). It is an urban monument."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 ]"

    - Classe: Ornamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Cinzas
      Definição:
        pt: "Elemento de paisagismo urbano cinza, associado à infraestrutura convencionais (pavimentação, calçamento, monumentos). É ornamento urbano."
        es: "Elemento gris de paisajismo urbano, asociado a infraestructuras convencionales (pavimentación, pavimentación, monumentos). Es un adorno urbano."
        en: "Gray urban landscaping element, associated with conventional infrastructure (paving, paving, monuments). It is an urban ornament."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant ]"
      Códigos:
        código.abnt: "[ 1D.21.21 ]"

    - Classe: Poste.Luz.Pedestre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Amarelos
      Definição:
        pt: "Elemento de paisagismo urbano amarelo, vinculado à elementos energiazados o lumínicos. É poste de luz de baixa altura para pedestre."
        es: "Elemento amarillo de jardinería urbana, vinculado a elementos energizados o luminosos. Es un poste de luz peatonal de baja altura."
        en: "Yellow urban landscaping element, linked to energetic or luminous elements. It is low height pedestrian light pole."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_LightingDevices : OST_Signage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.08 ]"

    - Classe: Poste.Luz.Viário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Amarelos
      Definição:
        pt: "Elemento de paisagismo urbano amarelo, vinculado à elementos energiazados o lumínicos. É poste de luz altos para iluminação de avenidas."
        es: "Elemento de paisajismo urbano amarillo, vinculado a elementos energizados o luminosos. Son postes altos de luz para la iluminación de las avenidas."
        en: "Yellow urban landscaping element, linked to energetic or luminous elements. It is tall light pole for lighting avenues."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_LightingDevices : OST_Signage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.08 ]"

    - Classe: Poste.Energia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Amarelos
      Definição:
        pt: "Elemento de paisagismo urbano amarelo, vinculado à elementos energiazados o lumínicos. É poste de suporte de linha de energia."
        es: "Elemento amarillo de paisajismo urbano, vinculado a elementos energizados o luminosos. Es un poste de soporte para una línea eléctrica."
        en: "Yellow urban landscaping element, linked to energetic or luminous elements. It is power line support pole."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_LightingDevices : OST_Signage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.24.04 ]"

    - Classe: Semáforo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Amarelos
      Definição:
        pt: "Elemento de paisagismo urbano amarelo, vinculado à elementos energiazados o lumínicos. É sinal de trânsito urbano."
        es: "Elemento amarillo de paisajismo urbano, vinculado a elementos energizados o luminosos. Es una señal de tráfico urbana."
        en: "Yellow urban landscaping element, linked to energetic or luminous elements. It is an urban traffic sign."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_LightingDevices : OST_Signage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.08 ]"

    - Classe: Totem.Informativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Paisagísticos
        Niv3: Urbanísticos
        Niv4: Urbanos.Amarelos
      Definição:
        pt: "Elemento de paisagismo urbano amarelo, vinculado à elementos energiazados o lumínicos. É totem de informação urbana."
        es: "Elemento amarillo de paisajismo urbano, vinculado a elementos energizados o luminosos. Es un tótem de información urbana."
        en: "Yellow urban landscaping element, linked to energetic or luminous elements. It is a totem of urban information."
      Elementos:
        categoria.revit: "[ OST_SiteRegion : OST_SiteSurface : OST_Entourage : OST_LightingDevices : OST_Signage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 1D.21.21 : 3E.08.08 ]"

    - Classe: Agua.em.Espelho
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Azul.Urbano
      Definição:
        pt: "Elemento paisagístico ornamental de água rasa e calma, geralmente decorativa. Pode incluir plantas aquáticas, peixes ou esculturas. Refresca o ambiente e reflete o ambiente, ampliando a paisagem"
        es: "Un elemento paisajístico ornamental de aguas poco profundas y tranquilas, generalmente decorativo. Puede incluir plantas acuáticas, peces o esculturas. Refresca el entorno y refleja el entorno, ampliando el paisaje"
        en: "An ornamental landscape element of shallow and calm water, usually decorative. It can include aquatic plants, fish, or sculptures. Refreshes the environment and reflects the environment, enlarging the landscape"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Agua.em.Chafariz
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Azul.Urbano
      Definição:
        pt: "Elemento paisagístico ornamental que utiliza água em movimento para criar efeitos visuais, sonoros e sensoriais em jardins, praças e espaços públicos"
        es: "Elemento paisajístico ornamental que utiliza el agua en movimiento para crear efectos visuales, sonoros y sensoriales en jardines, plazas y espacios públicos"
        en: "Ornamental landscape element that uses moving water to create visual, sound and sensory effects in gardens, squares and public spaces"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Agua.em.Cascata
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Azul.Urbano
      Definição:
        pt: "Elemento paisagístico ornamental que simula o fluxo natural da água em queda, integrando estética, sombreamento, frescor e sonoridade ao projeto de paisagismo"
        es: "Elemento paisajístico ornamental que simula el fluir natural del agua en cascadas, integrando estética, sombras, frescor y sonoridad al proyecto paisajístico"
        en: "Ornamental landscaping element that simulates the natural flow of falling water, integrating aesthetics, shading, freshness and sound into the landscaping project"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Bosque
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Agrupamento denso de árvores, com aparência natural ou seminatural. Ideal para áreas de contemplação e refúgio de vida selvagem"
        es: "Agrupación densa de árboles, con apariencia natural o seminatural. Ideal para áreas de contemplación y refugio de vida silvestre"
        en: "Dense grouping of trees, with a natural or semi-natural appearance. Ideal for contemplation areas and wildlife refuge"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Alameda
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Um caminho ladeado por árvores, geralmente simétrico e com função estética e de sombreamento."
        es: "Sendero flanqueado por árboles, generalmente simétrico y con una función estética y de sombreado."
        en: "A path flanked by trees, usually symmetrical and with an aesthetic and shading function."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Bordadura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Faixa de vegetação usada para delimitar caminhos, canteiros ou edifícios. Geralmente composto por pequenas plantas com flores. Crie acabamento visual e organização espacial"
        es: "Franja de vegetación utilizada para delimitar caminos, parterres o edificios. Generalmente compuesto por plantas pequeñas y con flores. Crea acabado visual y organización espacial"
        en: "Strip of vegetation used to delimit paths, flowerbeds or buildings. Usually composed of small flowering plants. Create visual finish and spatial organization"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Canteiro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Classe utilizada para identificar e posicionar as plantas utilizadas nas calçadas de um empreendimento"
        es: "Clase utilizada para identificar y posicionar las plantas utilizadas en las aceras de un proyecto"
        en: "Class used to identify and position the plants used on the sidewalks of a development"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Maciço
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Agrupamento compacto de plantas da mesma espécie ou função para criar impacto visual, preenchimento ou realce. Pode ser arbustivo, herbáceo ou florido"
        es: "Agrupación compacta de plantas de la misma especie o función para crear impacto visual, relleno o resaltar. Puede ser arbustiva, herbácea o floreciente"
        en: "Compact grouping of plants of the same species or function to create visual impact, fill, or enhancement. It can be shrubby, herbaceous or flowery"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Renque
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Linha de plantas dispostas linearmente. Usado para sebes, delineamento ou marcação de eixos visuais"
        es: "Fila de plantas dispuestas linealmente. Se utiliza para setos, delimitaciones o marcado de ejes visuales"
        en: "Line of plants arranged linearly. Used for hedges, delineation or marking of visual axes"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Calçada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Plantas usadas nas calçadas de um projeto"
        es: "Plantas utilizadas en las aceras de un proyecto"
        en: "Plants used on the sidewalks of a project"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Pérgola
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Classe utilizada para identificar e posicionar as plantas utilizadas nas pérgolas de um projeto"
        es: "Clase utilizada para identificar y posicionar las plantas utilizadas en las pérgolas de un proyecto"
        en: "Class used to identify and position the plants used in the pergolas of a project"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Plantio.Gramado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Elemento paisagístico usado para identificar e posicionar áreas de piso de grama em um jardim ou projeto de paisagismo"
        es: "Elemento paisajístico utilizado para identificar y posicionar áreas de pisos de césped en un proyecto de jardín o paisajismo"
        en: "Landscape element used to identify and position areas of grass flooring in a garden or landscaping project"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Cerca.Viva
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Elemento paisagístico usado para identificar e posicionar plantas usadas como limites ou cercas"
        es: "Elemento paisajístico utilizado para identificar y posicionar plantas utilizadas como límites o cercas"
        en: "Landscape element used to identify and position plants used as boundaries or fences"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Corbelha
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Elemento paisagístico criado por associação de várias espécies formando um volume vegetal escultórico que pode combinar cores e texturas no jardim"
        es: "Elemento paisajístico creado por asociación de varias especies formando un volumen vegetal escultórico que puede combinar colores y texturas en el jardín"
        en: "Landscape element created by association of several species forming a sculptural plant volume that can combine colors and textures in the garden"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Praça.Seca
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Praça caracterizada pela pouca ou nula presença de elementos vegetação. Para descanso, meditação ou apreciação estética de elementos escultóricos. Inclui bancos."
        es: "Plaza caracterizada por la escasa o ninguna presencia de elementos vegetales. Para descansar, meditar o apreciar estéticamente los elementos escultóricos. Incluye asientos."
        en: "Square characterized by little or no presence of vegetation elements. For rest, meditation or aesthetic appreciation of sculptural elements. Includes seats."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Praça.Cívica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Praça caracterizada pela escasa presença de elementos vegetação. Grandes espaços preparados para eventos multitudinários, com elementos simbólicos e escultóricos. Inclui bancos."
        es: "Plaza caracterizada por la ligera presencia de elementos vegetales. Grandes espacios preparados para multitud de eventos, con elementos simbólicos y escultóricos. Incluye asientos."
        en: "Square characterized by the slight presence of vegetation elements. Large spaces prepared for multitudinous events, with symbolic and sculptural elements. Includes seats."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Praça.Recreativa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Praça com abundante presença de elementos vegetação e instalações de objetos recreativos para jóvens e adultos. Preparada com equipamentos para a terceira idade, inclui bancos e mesas para jogos."
        es: "Plaza con abundante presencia de elementos, vegetación e instalaciones recreativas para jóvenes y adultos. Preparado con material para personas mayores, incluye bancos y mesas para juegos."
        en: "Square with abundant presence of elements, vegetation and installations of recreational objects for young people and adults. Prepared with equipment for the elderly, it includes benches and tables for games."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Praça.Comercial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Praça com abundante presença de elementos vegetação e instalações de objetos recreativos para todas as idades. Preparada para a instalação de postos de vendas, pode ser um borde de avenida e servir como espaço de transferência modal de transporte público."
        es: "Plaza con abundante presencia de elementos, vegetación e instalaciones de recreo para todas las edades. Preparado para la instalación de puestos de venta, puede ser un borde de avenida y servir como espacio para la transferencia modal del transporte público."
        en: "Square with abundant presence of elements, vegetation and installations of recreational objects for all ages. Prepared for the installation of sales stations, it can be an avenue edge and serve as a space for the modal transfer of public transport."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Praça.Infantil
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Praça com abundante presença de elementos vegetação e instalações de objetos recreativos para todas as idades. Preparada para receber crianças e adultos, preferencialmente localizada em ruas tranquilas, com pouca movimentação veicular. Preparada para a convivência de adultos e crianças. "
        es: "Plaza con abundante presencia de elementos, vegetación e instalaciones de recreo para todas las edades. Preparado para recibir niños y adultos, preferiblemente situados en calles tranquilas, con poco movimiento vehicular. Preparado para la convivencia de adultos y niños."
        en: "Square with abundant presence of elements, vegetation and installations of recreational objects for all ages. Prepared to receive children and adults, preferably located in quiet streets, with little vehicular movement. Prepared for the coexistence of adults and children."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Jardim.Contemplativo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Espaço verde ou seco para descanso, meditação ou apreciação estética. Inclui bancos, especiarias aromáticas, sombreamento e elementos sensoriais"
        es: "Espacio verde o seco para el descanso, la meditación o la apreciación estética. Incluye bancos, especies aromáticas, sombreado y elementos sensoriales"
        en: "Green or dry space for rest, meditation or aesthetic appreciation. Includes benches, aromatic spices, shading and sensory elements"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Jardim.Formal
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Jardim com arranjo simétrico e geométrico de plantas. Plantas podadas. Inspiração clássica (francês, italiano). Use bordas, linhas e lagoas reflexivas"
        es: "Jardín con disposición simétrica y geométrica de plantas. Plantas podadas. Inspiración clásica (francés, italiano). Utiliza bordes, filas y estanques reflectantes"
        en: "Garden with symmetrical and geometric arrangement of plants. Pruned plants. Classical inspiration (French, Italian). Use reflective edges, lines and ponds"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Jardim.Informal
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Jardim assimétrico, com formas orgânicas e vegetação mais livre. Inspiração naturalista (inglesa ou tropical). Promove a biodiversidade e o senso de naturalidade"
        es: "Jardín asimétrico, con formas orgánicas y vegetación más libre. De inspiración naturalista (inglés o tropical). Favorece la biodiversidad y la sensación de naturalidad"
        en: "Asymmetrical garden, with organic shapes and freer vegetation. Naturalistic inspiration (English or tropical). Promotes biodiversity and a sense of naturalness"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Jardim.Zen
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Verde.Urbano
      Definição:
        pt: "Jardim minimalista e contemplativo, feito de pedras ornamentais (granito, seixos, quartzito, basalto) com cascalho ou areia para cobrir o solo. Plantas xerófitas (adaptadas à seca), como suculentas e cactos. Uso de troncos, esculturas ou lanternas como pontos focais. Simetria ou assimetria controlada. Texturas contrastantes entre rochas e vegetação"
        es: "Jardín minimalista y contemplativo, hecho de piedras ornamentales (granito, guijarros, cuarcita, basalto) con grava o arena para cubrir el suelo. Plantas xerófitas (adaptadas a la sequía), como suculentas y cactus. Uso de troncos, esculturas o linternas como puntos focales. Simetría o asimetría controlada. Texturas contrastantes entre rocas y vegetación"
        en: "Minimalist and contemplative garden, made of ornamental stones (granite, pebbles, quartzite, basalt) with gravel or sand to cover the ground. Xerophytic (drought-adapted) plants, such as succulents and cacti. Use of logs, sculptures, or lanterns as focal points. Symmetry or controlled asymmetry. Contrasting textures between rocks and vegetation"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Área.Mineral
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Cinza.Urbano
      Definição:
        pt: "Elemento paisagístico usado para identificar e posicionar as áreas de piso seco de um jardim ou projeto de paisagismo"
        es: "Elemento paisajístico utilizado para identificar y posicionar las zonas de suelo seco de un jardín o proyecto de paisajismo"
        en: "Landscape element used to identify and position the dry floor areas of a garden or landscaping project"
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Banco.de.Praça
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Cinza.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Banco de praça pública."
        es: "Elemento paisajístico Banco de plaza."
        en: "Landscape element like Public Square Bench."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12 ]"

    - Classe: Mesa.de.Praça
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Cinza.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Mesa de praça pública."
        es: "Elemento paisajístico Mesa de plaza pública."
        en: "Landscape element like Public square table."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Jogo.de.Praça
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Cinza.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Mesa de Jogos para praça pública."
        es: "Elemento paisajístico Mesa de Juegos para la plaza pública."
        en: "Landscaping element like Games Table for public square."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Escultura.de.Praça
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Cinza.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Escultura de praça pública."
        es: "Elemento paisajístico Escultura de una plaza pública."
        en: "Landscape element like Sculpture of a public square."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Monumento.Cívico
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Cinza.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Monumento de praça pública."
        es: "Elemento paisajístico Monumento a una plaza pública."
        en: "Landscape element like Monument of a public square."
      Elementos:
        categoria.revit: "[ OST_Planting : OST_PlantingHiddenLines : OST_Floors : OST_Furniture : OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.02.12.02 ]"

    - Classe: Poste.de.Luz
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Amarelo.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Poste de iluminação pública."
        es: "Elemento paisajístico tipo Poste de alumbrado público."
        en: "Landscape element like Public lighting pole."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_DataDevices , OST_ElectricalConnector , OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.28.02 ]"

    - Classe: Totem
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Paisagismo
        Niv3: Composições.Paisagísticas
        Niv4: Amarelo.Urbano
      Definição:
        pt: "Elemento paisagístico tipo Totem ou Painel usado para informar."
        es: "Elemento paisajístico tipo Tótem o Panel usados para informar."
        en: "Landscape element such as Totem or Panel used to inform."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_DataDevices , OST_ElectricalConnector , OST_ElectricalFixtures ]"
        classe.ifc: "[ IfcGeographicElement : IfcSlab : IfcPavement : IfcKerb : IfcPlant : IfcLamp : IfcLightFixture : IfcSignal : IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.56.02 ]"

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
        nome: IDS_NACIONAL
        classe: BIMBR.Especificações
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para administração publica."

    - Indivíduo:
        nome: IDS_NACIONAL_Anexos
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner dos apêndices de requisitos BIM para administração publica."

    - Indivíduo:
        nome: IDS_NACIONAL_Aplicabilidade
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner das condições de aplicabilidade dos requisitos catalogadas."

    - Indivíduo:
        nome: IDS_NACIONAL_Disciplinas
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner das disciplinas catalogadas para requisitos BIM na administração publica."

    - Indivíduo:
        nome: IDS_NACIONAL_Requisitos
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner dos requisitos catalogadas para requisitos BIM na administração publica."

    - Indivíduo:
        nome: IDS_NAC_Anexo_A
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice A de requisitos BIM para administração publica."
          usado.para: "Identificar, objetos, circunstâncias, fases, usos e todos os campos codificados. É o que ativa o resto da planilha."
          quem.preenche: "Parte requerente; no repasse, o gestor do programa pode entregá-la pronta"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_B
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice B de requisitos BIM para administração publica."
          usado.para: "Para cada uso selecionado: decisão apoiada, resultado, marco, evidência."
          quem.preenche: "Parte requerente"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_C
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice C de requisitos BIM para administração publica."
          usado.para: "Declara o que cada objeto do modelo deve conter em cada fase. O órgão que preenche só amplia."
          quem.preenche: "Padrão nacional; o órgão pode ampliar"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_D
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice D de requisitos BIM para administração publica."
          usado.para: "Marcos, contêineres, formatos, responsáveis."
          quem.preenche: "Órgão fixa os marcos; a fornecedora detalha na mobilização"
          quando.preencher: "Base antes do edital; detalhe após a assinatura."

    - Indivíduo:
        nome: IDS_NAC_Anexo_E
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice E de requisitos BIM para administração publica."
          usado.para: "Como a fornecedora líder vai atender ao Anexo. A aba E é a lista de conferência do órgão."
          quem.preenche: "Parte fornecedora líder elabora; o órgão confere na aba E e aprova"
          quando.preencher: "Após a assinatura (pré-contratual só se a ficha exigir)."

    - Indivíduo:
        nome: IDS_NAC_Anexo_F
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice F de requisitos BIM para administração publica."
          usado.para: "EAP, seleção dos elementos, extração, composição, trilha de medição."
          quem.preenche: "Parte requerente fixa a EAP e a medição; a fornecedora líder completa a seleção dos elementos e a regra de extração"
          quando.preencher: "EAP e medição antes do edital; o restante antes da extração."

    - Indivíduo:
        nome: IDS_NAC_Anexo_G
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice G de requisitos BIM para administração publica."
          usado.para: "Definir os métodos, as tolerâncias, as evidências e a gravidade de cada verificação."
          quem.preenche: "Parte requerente fixa; a fornecedora autoverifica"
          quando.preencher: "Antes do edital (padrão nacional pré-preenchido)."

    - Indivíduo:
        nome: IDS_NAC_Anexo_H
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice H de requisitos BIM para administração publica."
          usado.para: "Modelos, levantamentos, bibliotecas e documentos que o órgão entrega."
          quem.preenche: "Parte requerente"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_I
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice I de requisitos BIM para administração publica."
          usado.para: "Dados e documentos para a operação, sistema de destino, responsável pela atualização."
          quem.preenche: "Operação/manutenção define; a fornecedora entrega"
          quando.preencher: "Antes do edital, se houver transição para a operação."

    - Indivíduo:
        nome: IDS_NAC_Anexo_J
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice J de requisitos BIM para administração publica."
          usado.para: "Decisões que alteram prazo, escopo ou conteúdo da informação."
          quem.preenche: "Quem decide"
          quando.preencher: "Iniciado antes do edital. Mantido durante o contrato."

    - Indivíduo:
        nome: IDS_NAC_Bloco_1
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 1 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-2 Lotes ou contratos simultâneos"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 1  — Identificação (reaproveitar o que o Termo de Referência e, no repasse, o Transferegov/ObrasGov já registram)"

    - Indivíduo:
        nome: IDS_NAC_Bloco_2
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 2 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: IDS_NAC_Bloco_3
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 3 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: IDS_NAC_Bloco_4
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 4 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 4 — Informação para a análise do repasse (só com MD-3)"

    - Indivíduo:
        nome: IDS_NAC_B_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Uso BIM"
          que.registrar: "Código da lista nacional (U-01 a U-15, seção 5.1) ou uso adicional declarado (RQ-5.03)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Decisão apoiada"
          que.registrar: "Uma das decisões do RQ-4.02, com a fase em que ocorre."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Requisitos"
          que.registrar: "Identificadores RQ deste Anexo que o uso ativa (seção 5.1). Requisitos fixos do cap. 6 são listados uma vez, na linha 'Padrão de informação'."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Resultado esperado"
          que.registrar: "O que o uso produz, em uma frase verificável (seção 5.1 ou definição do uso adicional)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Marco de entrega"
          que.registrar: "Marco do Apêndice D em que o resultado é submetido."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Verificação"
          que.registrar: "Tipos de verificação (A, G, T) e linha do Apêndice G."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Evidência"
          que.registrar: "Documento ou registro que prova o atendimento (relatório IDS, relatório de coordenação, planilha com ART, ata de aceite)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Responsável"
          que.registrar: "PFL para produzir; PR para aceitar; financiador quando executa a verificação A (RQ-1.05)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_D_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Marco"
          que.registrar: "Identificador (M1, M2…), nome, fase (F0–F7) e decisão do RQ-4.02. Um marco de aceite por fase abrangida é sempre exigido (RQ-7.01)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Data ou evento"
          que.registrar: "Data-limite ou evento ('30 dias após aceite de M2'). Preferir evento quando o cronograma depender de aceites."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Contêiner"
          que.registrar: "Nome do contêiner (regra do RQ-6.08 ou 'conforme BEP') e tipo: modelo IFC, federado, relatório, documento derivado."
          quem.registra: "Parte requerente; PFL detalha"
          quando.registrar: "Antes do edital, BEP"

    - Indivíduo:
        nome: IDS_NAC_D_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Disciplina ou sistema"
          que.registrar: "Da lista do RQ-6.03."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Formato"
          que.registrar: "IFC no esquema declarado, PDF/A, BCF, planilha. Formato complementar só se previsto no TR com justificativa (RQ-6.04), sempre além do IFC."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Responsável"
          que.registrar: "PFL (produz); PR (aceita); financiador (verificação A), quando houver."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Estado esperado após aceite"
          que.registrar: "Estado da ABNT PR 1015 esperado após o marco (RQ-8.04); em marco de aceite, 'Publicado'."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Dependências"
          que.registrar: "Contêineres que precisam estar aceitos antes (por exemplo, arquitetura aceita antes de instalações no mesmo marco)."
          quem.registra: "PFL, no BEP"
          quando.registrar: "BEP"

    - Indivíduo:
        nome: IDS_NAC_D_09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Verificação"
          que.registrar: "Linhas do Apêndice G aplicáveis."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_E_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_E"
          bimbr.apêndice: "Anexo E"
          bimbr.coluna: "Seção, título, conteúdo mínimo e requisito"
          que.registrar: "Roteiro do Apêndice E do Anexo. Já preenchidos; não alterar."
          quem.registra: "Padrão nacional"
          quando.registrar: "—"

    - Indivíduo:
        nome: IDS_NAC_E_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_E"
          bimbr.apêndice: "Anexo E"
          bimbr.coluna: "Atende?"
          que.registrar: "S (atende), Parcial ou N (não atende)."
          quem.registra: "Parte requerente"
          quando.registrar: "Ao receber cada revisão do BEP"

    - Indivíduo:
        nome: IDS_NAC_E_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_E"
          bimbr.apêndice: "Anexo E"
          bimbr.coluna: "Observação do órgão"
          que.registrar: "O que falta ou deve ser corrigido, com referência à página ou item do BEP."
          quem.registra: "Parte requerente"
          quando.registrar: "Ao receber cada revisão do BEP"

    - Indivíduo:
        nome: IDS_NAC_F_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Grupo (1º nível da EAP)"
          que.registrar: "Conforme o RQ-10.01: estrutura definida pelo órgão; referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_F_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "CodigoEAP"
          que.registrar: "Código do pacote (RQ-10.02), único no empreendimento; é o valor gravado na propriedade CodigoEAP dos elementos (RQ-6.15)."
          quem.registra: "PR define a estrutura; PFL codifica"
          quando.registrar: "Antes do edital; F3"

    - Indivíduo:
        nome: IDS_NAC_F_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Seleção dos elementos"
          que.registrar: "Entidade IFC e PredefinedType, propriedade (por exemplo, LoadBearing) e, quando útil, a classe do sistema de classificação adotado."
          quem.registra: "PFL"
          quando.registrar: "F3"

    - Indivíduo:
        nome: IDS_NAC_F_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Regra de extração"
          que.registrar: "Grandeza do IFC (Qto_), camada do IfcMaterialLayerSet ou propriedade; dedução ou agregação; arredondamento; unidade e, quando diferir da unidade da composição de referência, a regra de conversão (RQ-10.05, RQ-10.06, RQ-10.16)."
          quem.registra: "PFL, conforme cap. 10"
          quando.registrar: "F3"

    - Indivíduo:
        nome: IDS_NAC_F_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Item da planilha"
          que.registrar: "Preenchido só quando o pacote tiver mais de uma regra de extração: número do item da planilha orçamentária a que a regra se refere. Nos demais casos fica em branco, e a ligação com os itens é a da planilha (RQ-10.09). Item sem representação no modelo é marcado como tal, com remissão à memória de cálculo (RQ-10.07)."
          quem.registra: "PFL"
          quando.registrar: "F3"

    - Indivíduo:
        nome: IDS_NAC_F_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Medição"
          que.registrar: "Preço unitário: grandeza medida por pacote. Demais regimes: evento(s) de pagamento a que o pacote contribui (tabela de eventos)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_G_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Requisito"
          que.registrar: "Identificador RQ ou item do Apêndice C."
          quem.registra: "Padrão nacional; o órgão acrescenta linhas"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_G_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Dimensão"
          que.registrar: "Interoperabilidade, referenciamento, estrutura espacial, identificação, classificação, coordenação, alfanumérica, documental, governança da entrega."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Critério 19650-4"
          que.registrar: "Ambiente comum de dados, conformidade, continuidade, comunicação, consistência ou completude — seção 7 da ABNT NBR ISO 19650-4 (RQ-11.06)."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Tipo de verificação"
          que.registrar: "A (IDS), G (coordenação), T (técnica)."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Método"
          que.registrar: "Como se testa."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Tolerância"
          que.registrar: "Limite aceito; o órgão ajusta."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_G_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Severidade"
          que.registrar: "Bloqueante, maior, menor (RQ-11.08). Falhas do cap. 6 são bloqueantes."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Evidência e responsável"
          que.registrar: "Relatório IDS, de coordenação, BCF, parecer; PFL autoverifica, PR (ou financiador) verifica."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Prazo"
          que.registrar: "Prazo de verificação do RQ-11.10, fixado no TR."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Recurso"
          que.registrar: "Nome e tipo (modelo de referência ou do ativo, levantamento, programa de necessidades, biblioteca, padrão, manual)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Identificação e revisão"
          que.registrar: "Código, título, revisão, data; contêiner no CDE."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Formato e acesso"
          que.registrar: "IFC, PDF/A, planilha, nuvem de pontos etc.; onde se obtém."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Natureza"
          que.registrar: "Padrão a cumprir · recurso de referência · levantamento · modelo fornecido."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Confiabilidade"
          que.registrar: "Verificado (o órgão responde); não verificado (a PFL confere); indicativo (só orientação)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Restrições"
          que.registrar: "Direitos autorais, sigilo, dados pessoais, validade."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Limitações encontradas"
          que.registrar: "Inconsistências apontadas pela PFL na mobilização e decisão do órgão."
          quem.registra: "PFL registra; PR decide"
          quando.registrar: "Mobilização"

    - Indivíduo:
        nome: IDS_NAC_I_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Objeto do ativo"
          que.registrar: "Classe IFC e tipo dos elementos que o órgão mantém; referência ao Apêndice C, fase F7."
          quem.registra: "Parte requerente (manutenção)"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Informação exigida"
          que.registrar: "Propriedades (Pset_ da ABNT NBR ISO 16739-1 ou do conjunto do órgão): identificação, localização, sistema atendido, fabricante, modelo, série, garantia, data de instalação, condição e estado operacional na entrega, criticidade para o funcionamento do prédio, com a fonte de cada dado (documento, placa do equipamento ou levantamento). Dado indisponível fica vazio (RQ-6.06) e é listado, com o motivo, na entrega para operação."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Documentos"
          que.registrar: "Manual de uso, operação e manutenção (ABNT NBR 14037), programa de manutenção (ABNT NBR 5674), manuais dos equipamentos, certificados, testes de comissionamento e garantias, associados ao elemento ou à edificação por IfcDocumentInformation; e as instruções de atualização do modelo e dos dados (RQ-12.07)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Dados de manutenção e desempenho"
          que.registrar: "Quando a operação os usar: vida útil de projeto e histórico de intervenções, como propriedades do elemento (coluna 'Informação exigida'); consumo de energia e de água referenciado ao identificador do sistema ou do ambiente, sem exigir sensores ou medição automática."
          quem.registra: "Operação/manutenção define"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Sistema de destino"
          que.registrar: "Sistema de gestão de ativos ou manutenção do órgão e formato de importação (IFC, tabela acordada); exigência de que o como construído seja importável sem recodificação. Quando os dados ficarem nesse sistema, o modelo guarda o identificador de ligação, a fonte oficial e a data da última sincronização."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Codificação de ativos"
          que.registrar: "Código de patrimônio ou de manutenção do órgão, em propriedade nomeada, ligado ao GlobalId."
          quem.registra: "PR define; PFL grava"
          quando.registrar: "F6"

    - Indivíduo:
        nome: IDS_NAC_I_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Responsável pela atualização"
          que.registrar: "Quem mantém o modelo do ativo após o recebimento, com que periodicidade ou gatilho. A cada intervenção, o modelo guarda a data e a referência ao registro no sistema de manutenção; a ordem de serviço permanece nesse sistema."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_J_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Identificador"
          que.registrar: "RD-nnn, sequencial no contrato."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Data e responsável"
          que.registrar: "Data; fiscal técnico ou gestor do contrato que decide."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Requisito afetado"
          que.registrar: "Identificador RQ ou item dos Apêndices C, D, G, com o trecho afetado."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Decisão"
          que.registrar: "O que muda, em uma frase; contêineres e marcos atingidos."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Motivo"
          que.registrar: "Fato de origem; referência à ocorrência (BCF, relatório de verificação, ata)."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Vigência"
          que.registrar: "Marco(s) para os quais vale; se permanente, dizê-lo."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Risco e medida compensatória"
          que.registrar: "Efeito sobre a informação e mitigação (obrigatório em desvio de requisito)."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Efeito sobre prazo, preço e apêndices"
          que.registrar: "Se altera cronograma ou valor; quais apêndices são revisados e em que revisão."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Aprovação"
          que.registrar: "Autoridade que aprova, quando diferente de quem decide."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_A1.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A1.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 1"
          é.pertencente.a: "IDS_NAC_Bloco_1"
          é.bimbr.origem: "IDS_NAC_RQ-1.01"
          descrição: "identificação do TR e do processo"
          como.registrar: "Número do Termo de Referência e do processo administrativo. Copiar do TR."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A1.02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A1.02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 1"
          é.pertencente.a: "IDS_NAC_Bloco_1"
          é.bimbr.origem: "IDS_NAC_RQ-1.01"
          descrição: "objeto: projeto, obra, projeto e obra, fiscalização, outro"
          como.registrar: "Uma das opções: projeto, obra, projeto e obra, fiscalização ou outro. O detalhe (OB-1 a OB-9) vai no campo A2.02."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A1.03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A1.03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 1"
          é.pertencente.a: "IDS_NAC_Bloco_1"
          é.bimbr.origem: "IDS_NAC_RQ-1.01"
          descrição: "nome e código do empreendimento"
          como.registrar: "Nome e código do empreendimento. O código é o mesmo usado em IfcProject.Name (RQ-6.06) e nos nomes dos contêineres."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.OB
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.OB"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Objeto"
          descrição: "Objeto da contratação (seção 4.2)"
          como.registrar: "OB-1 levantamento · OB-2 só projeto · OB-3 adaptação de projeto de referência e obra · OB-4 obra com projeto em modelos BIM · OB-5 obra com projeto em desenhos 2D · OB-6 projeto e obra · OB-7 operação e manutenção · OB-8 concessão/PPP · OB-9 gerenciamento ou apoio"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.RG
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.RG"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Regime"
          descrição: "Regime de execução (Lei nº 14.133/2021, art. 46)"
          como.registrar: "Define a trilha de medição (RQ-10.15): preço unitário → quantidade por pacote; demais regimes → eventos de pagamento."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD1
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD1"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-1 Edificação existente ou terreno com interferências"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD2
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD2"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-2 Lotes ou contratos simultâneos"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD3
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD3"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD4
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD4"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-4 Execução direta pela equipe do órgão"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F0
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F0"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F0 Planejamento e condições existentes"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F1
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F1"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F1 Estudo preliminar"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F2
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F2"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F2 Anteprojeto"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F3
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F3"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F3 Projeto básico"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F4
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F4"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F4 Projeto executivo"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F5
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F5"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F5 Execução"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F6
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F6"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F6 Como construído e recebimento"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F7
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F7"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F7 Operação e manutenção"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-01 Levantamento das condições existentes"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-02 Programa, alternativas e desempenho"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-03 Elaboração dos modelos das disciplinas"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U04"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-04 Detecção de interferências e compatibilização"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U05"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-05 Revisão dos modelos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U06"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-06 Extração de quantitativos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U07"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-07 Documentação gráfica extraída dos modelos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U08"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-08 Orçamentação"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U09"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-09 Planejamento da execução"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U10"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-10 Controle da execução"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U11"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-11 Atualização como construído"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U12"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-12 Gerenciamento e manutenção"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U13"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-13 Renovação e fim de vida"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U14"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-14 Saúde e segurança"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U15"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-15 Visualização e comunicação"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.TR
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.TR"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Transição"
          descrição: "Há transição para operação/manutenção ao fim do contrato?"
          como.registrar: "S ativa o Apêndice I (RQ-7.08, RQ-12.07)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-1.02"
          descrição: "fases abrangidas"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.01"
          descrição: "OB-1 a OB-9"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.01"
          descrição: "MD-1 a MD-4, se houver"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.04"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.01"
          descrição: "regime do art. 46 da Lei nº 14.133/2021"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.05"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.02"
          descrição: "outras decisões do órgão, se houver"
          como.registrar: "Lista do RQ-4.02 mais as do órgão; cada uma ligada a um marco do Apêndice D."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.06"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.09"
          descrição: "precisão posicional e dimensional"
          como.registrar: "Tolerância do levantamento, em centímetros, por tipo de elemento se necessário (por exemplo, ± 2 cm em elementos construídos; ± 5 cm em redes enterradas)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.07"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.09"
          descrição: "o que se levanta: envoltória, interiores, redes, terreno"
          como.registrar: "O que entra no levantamento: envoltória, interiores, redes, terreno, ou combinação. O que não entra é declarado como não levantado."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.08"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.09"
          descrição: "topografia, varredura a laser, fotogrametria, cadastro"
          como.registrar: "Métodos admitidos; mais de um pode ser indicado. Em branco, qualquer método que atinja a precisão declarada."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.09"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.10"
          descrição: "o que pode e o que não pode ser alterado na adaptação"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.10"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.12"
          descrição: "periodicidade ou evento de atualização"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.11"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.13"
          descrição: "periodicidade da auditoria"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.12"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.14"
          descrição: "propriedade e valores, por exemplo: Existente, Demolir, Novo"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.13"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.15"
          descrição: "parte requerente, gerenciadora (OB-9) ou lote líder"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.14"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-5.01"
          descrição: "usos selecionados U-01 a U-15"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.15"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-5.03"
          descrição: "usos adicionais do órgão, se houver"
          como.registrar: "Seis itens obrigatórios por uso: nome, definição, fases, resultado, evidência, requisitos no Apêndice C."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.16
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.16"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-7.01"
          descrição: "marcos intermediários, se houver"
          como.registrar: "Além do marco de aceite de cada fase, que é sempre exigido. Detalhar no Apêndice D."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.17
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.17"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-7.06"
          descrição: "ampliações do órgão ao Apêndice C, se houver"
          como.registrar: "Só ampliação; a tabela nacional mínima não pode ser reduzida."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.18
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.18"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.01"
          descrição: "parte requerente (padrão) ou parte fornecedora líder, com as condições de acesso e de entrega do acervo"
          como.registrar: "Parte requerente por padrão."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.19
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.19"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.04"
          descrição: "correspondência dos rótulos da plataforma; estações internas de verificação, se houver"
          como.registrar: "Só quando a plataforma usar rótulos diferentes de E, C, P e A: indicar a correspondência. Estações internas de verificação, se houver, como subdivisões de Compartilhado."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.20
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.20"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.06"
          descrição: "regra de nomenclatura de arquivos: a mesma do A3.04"
          como.registrar: "Preenchido automaticamente: igual ao A3.04 (RQ-6.08). Complementar aos metadados."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.21
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.21"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.12"
          descrição: "periodicidade"
          como.registrar: "Periodicidade da cópia de segurança do acervo, compatível com o ritmo de entregas (por exemplo, diária ou semanal)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.22
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.22"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.12"
          descrição: "localização da hospedagem dos dados e regime de transferência internacional, conforme a Lei nº 13.709/2018"
          como.registrar: "Onde os dados ficam hospedados (país) e se há transferência internacional, conforme a Lei nº 13.709/2018."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.23
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.23"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-9.01"
          descrição: "BEP pré-contratual exigido na proposta: sim / não"
          como.registrar: "Sim ou não. Se sim, dizer se é pontuado, nos limites da Lei nº 14.133/2021."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.24
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.24"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-9.02"
          descrição: "prazo de entrega do BEP"
          como.registrar: "Fixado no TR; após a reunião de partida e antes da primeira entrega. [No TR]"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.25
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.25"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-9.07"
          descrição: "treinamento da equipe do órgão: não exigido / exigido, com carga mínima"
          como.registrar: "Exigido automaticamente se o CDE for da fornecedora; caso contrário, o órgão decide.  [No TR ou no BEP]"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.26
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.26"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.10"
          descrição: "prazo de verificação, em dias úteis"
          como.registrar: "Prazo da parte requerente para verificar cada entrega, em dias úteis. Compatibilizar com o cronograma do TR."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.27
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.27"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.10"
          descrição: "prazo de reapresentação, em dias úteis"
          como.registrar: "Prazo da parte fornecedora líder para reapresentar uma entrega devolvida, em dias úteis."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.28
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.28"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.10"
          descrição: "número máximo de reapresentações"
          como.registrar: "Número máximo de reapresentações da mesma entrega antes de configurar inexecução parcial."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.29
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.29"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.12"
          descrição: "modelo de registro de decisão"
          como.registrar: "Modelo do órgão ou o modelo nacional (Apêndice J)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.30
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.30"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-12.04"
          descrição: "marco de atualização do como construído"
          como.registrar: "Marco em que o como construído é atualizado durante a execução; sugestão: a cada medição.  [Antes do edital (obra)]"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.31
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.31"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-12.08"
          descrição: "prazo de guarda, conforme tabela de temporalidade do órgão"
          como.registrar: "Prazo de guarda dos modelos e registros conforme a tabela de temporalidade do órgão."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.01"
          descrição: "esquema IFC (hoje IFC4 ou IFC4X3_ADD2)"
          como.registrar: "Esquema vigente na data do edital (hoje IFC4 ou IFC4X3_ADD2); mudança entre marcos só pelo próprio RQ-6.01."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.03"
          descrição: "disciplinas e sistemas da contratação"
          como.registrar: "Lista fechada; cada item gera um contêiner IFC."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.06"
          descrição: "código"
          como.registrar: "Código do empreendimento, gravado em IfcProject.Name. Sem código próprio do órgão, é o número do contrato ou, na falta dele, o do processo."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.04"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.08"
          descrição: "regra de nomenclatura do órgão ou 'conforme BEP'"
          como.registrar: "Regra do órgão ou 'conforme BEP'."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.05"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.10"
          descrição: "convenção de nomes de pavimento"
          como.registrar: "Por exemplo: '00 Térreo', '01 Pavimento 1', '-01 Subsolo'."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.06"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.11"
          descrição: "nome da propriedade de catálogo do órgão; sugestão CodigoAmbiente"
          como.registrar: "Só quando o órgão já mantém o código do tipo de ambiente como propriedade; caso contrário, em branco e o código vai em ObjectType."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.07"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.11"
          descrição: "programa de necessidades e seu catálogo de ambientes"
          como.registrar: "Programa de necessidades anexo ao TR e o catálogo de tipos de ambiente. Vários ambientes podem ter o mesmo código de catálogo; o Name é único por ambiente."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.08"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.12"
          descrição: "sistema de classificação adotado: nome e edição ou versão"
          como.registrar: "Nome do sistema de classificação da informação da construção e edição ou versão adotada. A correspondência IFC → classes é fornecida no Apêndice C (aba de correspondência) ou no Apêndice H."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.09"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.15"
          descrição: "nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao"
          como.registrar: "Nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao. Ativo apenas com uso de quantitativos, orçamento, planejamento ou medição."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.10"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.15"
          descrição: "referência da EAP"
          como.registrar: "Referência da EAP: 'Apêndice F' ou o documento do órgão que a define."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.11"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.17"
          descrição: "metro ou milímetro"
          como.registrar: "Unidade de comprimento dos modelos: metro ou milímetro, a mesma em todos os contêineres."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.12"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.18"
          descrição: "fase"
          como.registrar: "Fase em que a origem comum de projeto é fixada; em geral a primeira fase abrangida."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.13"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.19"
          descrição: "código EPSG da zona UTM"
          como.registrar: "Código EPSG da zona UTM do empreendimento em SIRGAS 2000 (por exemplo, 31982 para a zona 22S)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.14"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.01"
          descrição: "estrutura do primeiro nível da EAP (referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721)"
          como.registrar: "0"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.15"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.02"
          descrição: "estrutura do código, por exemplo GG.PP.pp"
          como.registrar: "Estrutura do código, por exemplo GG.PP.pp; o primeiro nível é o declarado no RQ-10.01."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.16
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.16"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.04"
          descrição: "fase a partir da qual os quantitativos do modelo são a referência"
          como.registrar: "Em geral, projeto executivo."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.17
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.17"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.09"
          descrição: "sistema de referência de custo e data-base"
          como.registrar: "Sistema de custos de referência (SINAPI, SICRO ou sistema do ente) e mês e ano de referência dos preços. Com recursos da União, o sistema segue o Decreto nº 7.983/2013."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.18
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.18"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.14"
          descrição: "lista, por exemplo: NaoIniciado, EmExecucao, Concluido, Removido"
          como.registrar: "Lista fechada dos valores de StatusExecucao; sugestão: NaoIniciado, EmExecucao, Concluido, Removido."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.19
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.19"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.14"
          descrição: "periodicidade ou marco de atualização"
          como.registrar: "Quando a parte fornecedora líder atualiza StatusExecucao e DataConclusao; sugestão: a cada medição."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.20
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.20"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.15"
          descrição: "trilha de medição: quantidade por pacote (preço unitário) ou eventos de pagamento (demais regimes)"
          como.registrar: "Decorre do regime: preço unitário → quantidade por pacote; demais regimes → tabela de eventos de pagamento (art. 46, § 9º). Detalhe no Apêndice F."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.21
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.21"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.18"
          descrição: "registros de campo digitais admitidos: fotografias, imagens 360°, vídeo, ortomosaico, nuvem de pontos"
          como.registrar: "Lista dos tipos de registro de campo admitidos como evidência complementar (fotografia, 360°, vídeo, ortomosaico, nuvem de pontos) ou 'não admitidos'. Não substituem o StatusExecucao nem o fiscal."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.22
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.22"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-11.04"
          descrição: "IDS aplicável"
          como.registrar: "Em branco se for o IDS nacional do esquema declarado; preencher só se o órgão usar IDS próprio ampliado."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.23
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.23"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-11.04"
          descrição: "tolerâncias de interferência e posição"
          como.registrar: "Tolerâncias por par de disciplinas; o detalhe vai na matriz de verificação (Apêndice G)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A4.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A4.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 4"
          é.pertencente.a: "IDS_NAC_Bloco_4"
          é.bimbr.origem: "IDS_NAC_RQ-1.05"
          descrição: "condições do financiador: CDE, IDS e pontos de decisão em que atua"
          como.registrar: "Só com o modificador MD-3 (transferência de recursos da União ou de outro ente). Indicar o CDE do financiador, o IDS que ele executa e em que marcos atua."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_Fase
        classe: BIMBR.Fase
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Modificador
        classe: BIMBR.Modificador
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Objeto
        classe: BIMBR.Objeto
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Regime
        classe: BIMBR.Regime
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Transição
        classe: BIMBR.Transição
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_UsoBIM
        classe: BIMBR.Uso
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_RQ-1.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Este Anexo integra o Termo de Referência [A1.01 identificação do TR e do processo] e aplica-se à contratação de [A1.02 objeto: projeto, obra, projeto e obra, fiscalização, outro] do empreendimento [A1.03 nome e código do empreendimento]."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O Anexo regula a produção, a troca, a gestão, a verificação, o aceite e a preservação da informação do empreendimento em BIM, nas fases [A2.01 fases abrangidas]. Não regula a solução técnica de projeto nem a execução física da obra, que seguem o Termo de Referência e as normas técnicas aplicáveis."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Em caso de divergência, prevalecem, nesta ordem: o Termo de Referência; este Anexo; os apêndices preenchidos pela parte requerente (Apêndices A a J); o Plano de Execução BIM da parte fornecedora líder, que não pode reduzir requisito deste Anexo. Requisitos de natureza F não são alterados pela parte requerente; os de natureza P são completados na ficha de aplicabilidade; os de natureza C só se aplicam quando a ficha ativa a condição correspondente. Desvio de requisito F só é admitido com justificativa técnica registrada na ficha e publicada com o edital."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte fornecedora líder deve ler o Anexo integralmente e declarar, na proposta ou no Plano de Execução BIM pré-contratual quando exigido, que tem capacidade de cumpri-lo, indicando eventuais pontos que dependam de informação a ser fornecida pela parte requerente."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : GP ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD3-T"
          quando.aplica: "Recursos de transferência (MD-3)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a obra ou o serviço for financiado por transferência de recursos da União, o instrumento de repasse condiciona a transferência à aplicação deste Anexo, nos termos do art. 5º, § 1º, do Decreto nº 10.306/2020. Nesse caso, o ente financiador define os requisitos de informação de seu interesse (capítulo 4) e pode executar a verificação automatizada (A) e receber as entregas no seu CDE [A4.01 condições do financiador: CDE, IDS e pontos de decisão em que atua], sem afastar as responsabilidades da parte requerente perante a parte fornecedora líder."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar quantitativos, orçamento, planejamento ou acompanhamento da execução, a parte requerente define a EAP no Apêndice F antes da publicação do edital, com o primeiro nível [A3.14 estrutura do primeiro nível da EAP (referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721)]."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.02"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Os níveis seguintes da EAP são definidos pela parte requerente, conforme a ABNT NBR ISO 21511 (decomposição completa, sem sobreposição, regra dos 100 %), até o nível do pacote de trabalho, que é a unidade de medição e de acompanhamento. Cada pacote tem um código único (CodigoEAP), estável durante toda a contratação, com a estrutura [A3.15 estrutura do código, por exemplo GG.PP.pp]."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.03"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Cada elemento do modelo pertence a um único pacote da EAP (RQ-6.15); cada pacote pertence a um único grupo do primeiro nível. Um item da planilha orçamentária pode abranger mais de um pacote; nesse caso, a quantidade do item é a soma das quantidades por pacote do relatório de quantitativos (RQ-10.08), e a quantidade atribuída a cada pacote consta de coluna ou tabela anexa à planilha (item × pacote × quantidade), elaborada a partir do relatório de quantitativos, que é a base do valor previsto de cada pacote (RQ-10.13); para item sem representação no modelo, a repartição vem da memória de cálculo (RQ-10.07). Pacote não se confunde com composição de custo: um pacote reúne os itens (composições) necessários a uma parte identificável da obra, e um mesmo elemento pode alimentar vários itens do seu pacote e, quando o Apêndice F assim declarar, itens de outros pacotes (por exemplo, a camada de reboco da parede alimenta o pacote de revestimentos), sem receber mais de um CodigoEAP. A mesma EAP, com os mesmos códigos, é usada no modelo, na planilha orçamentária, no cronograma físico-financeiro e nos boletins de medição; alteração da EAP depois da assinatura só por registro de decisão (Apêndice J) e, quando afetar preço ou prazo, por aditivo."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.04"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-F"
          quando.aplica: "Uso U-06 selecionado-Apêndice F preenchido."
          bimbr.ativo: "Não"
          bimbr.requisito: "Os quantitativos dos serviços indicados no Apêndice F como extraíveis do modelo são obtidos do modelo IFC, por pacote (CodigoEAP) e por elemento (GlobalId), a partir das grandezas e propriedades declaradas no Apêndice F, na fase [A3.16 fase a partir da qual os quantitativos do modelo são a referência]. A classificação pelo sistema adotado serve para localizar e agrupar os elementos; a correspondência com a composição de custo é declarada no Apêndice F e não depende de tabela de correspondência entre a norma e o sistema de custos."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Para cada serviço extraível, o Apêndice F declara, antes da extração e com aprovação da parte requerente: a grandeza do IFC usada (contagem, comprimento, área, volume, ou propriedade específica); a unidade; as inclusões e exclusões; as deduções (por exemplo, vãos); e o arredondamento. Regra não declarada não pode ser exigida nem invocada."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "O critério de medição do modelo deve ser o mesmo da composição de custo de referência do sistema declarado na ficha (RQ-10.09). Quando divergirem, o Apêndice F declara a regra de conversão entre a quantidade do modelo e a quantidade orçada."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quantitativos que não possam ser extraídos do modelo (serviços iniciais, administração da obra, itens sem representação geométrica, ajustes por regra externa) são acompanhados de memória de cálculo que indique a origem e o método, e são identificados no Apêndice F como sem representação no modelo."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.08"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Cada extração gera um relatório de quantitativos: planilha ou arquivo de dados exportado da ferramenta de extração, com o contêiner e a revisão do modelo de origem, a data, a ferramenta e, para cada pacote (CodigoEAP), as quantidades por grandeza e a lista dos elementos (GlobalId) de que vieram. O relatório é publicado no CDE junto com o contêiner. A cada nova revisão do modelo, um relatório de divergência lista as quantidades que mudaram e por quê."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A planilha orçamentária traz, para cada item, o CodigoEAP do pacote ou dos pacotes que abrange e o código da composição de referência. O sistema de referência de custo e a data-base dos preços são [A3.17 sistema de referência de custo e data-base]; com recursos da União, a referência segue o Decreto nº 7.983/2013: SINAPI para edificações, SICRO para infraestrutura de transportes, ou sistema justificado nos termos do decreto."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A correspondência entre item de orçamento, pacote e elementos do modelo é conferida cruzando a planilha orçamentária (RQ-10.09), que traz o CodigoEAP de cada item, com o Apêndice F, que registra, para cada pacote e, quando o pacote tiver mais de uma regra de extração, para cada item, a grandeza do modelo que o quantifica e o critério de seleção dos elementos (entidade, tipo, propriedade ou classificação). Todo item é rastreável a pelo menos um pacote; todo elemento do modelo é rastreável a pelo menos um item, salvo elementos declarados como de referência ou sem custo direto."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.11"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A planilha orçamentária e a memória de cálculo dos quantitativos têm anotação ou registro de responsabilidade técnica (ART ou RRT), conforme o art. 10 do Decreto nº 7.983/2013, e integram o projeto que acompanha o edital."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.12"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A revisão do orçamento acompanha a revisão do modelo: quando o relatório de divergência (RQ-10.08) altera quantidade de um item, a planilha é revisada e a revisão é referenciada ao contêiner e à revisão do modelo que a originou."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.13"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08-09"
          quando.aplica: "Usos U-08 ou U-09 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "O cronograma físico-financeiro, exigido na minuta de contrato pelo art. 12 do Decreto nº 7.983/2013 com a especificação física completa das etapas, é estruturado por pacote da EAP: um pacote pode ter mais de uma atividade, uma atividade pertence a um único pacote e cada atividade traz o CodigoEAP. O valor previsto de cada pacote é a soma, item a item, da quantidade atribuída ao pacote multiplicada pelo preço unitário do item, e a soma dos pacotes é igual ao valor do contrato. Sem o uso U-06, a parte requerente fornece a planilha orçamentária e a tabela item × pacote (RQ-10.03), listadas no Apêndice H."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.14"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar o acompanhamento da execução, cada elemento do modelo recebe, no conjunto de propriedades da contratação (RQ-6.15), as propriedades StatusExecucao, com valor da lista fechada [A3.18 lista, por exemplo: NaoIniciado, EmExecucao, Concluido, Removido], e DataConclusao (data). As propriedades são atualizadas pela parte fornecedora líder a cada marco [A3.19 periodicidade ou marco de atualização] e verificadas pela fiscalização."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A sistemática de medição decorre do regime de execução declarado na ficha (RQ-4.01) e é registrada no Apêndice F antes do edital, em uma de duas trilhas. Na empreitada por preço unitário, mede-se a quantidade executada de cada pacote (unidades, comprimento, área ou volume dos elementos executados), extraída do modelo pela regra do Apêndice F. Nos regimes por preço global, empreitada integral, tarefa, contratação integrada e semi-integrada, a medição é por etapas do cronograma físico-financeiro vinculadas a metas de resultado (Lei nº 14.133/2021, art. 46, § 9º): o Apêndice F traz a tabela de eventos de pagamento, com a etapa ou o resultado, o critério de conclusão, a evidência e o valor ou percentual de cada evento, e o modelo com StatusExecucao atualizado é a evidência de que a etapa se concluiu — não a origem de uma quantidade a pagar. Cada evento indica os pacotes (CodigoEAP) ou a parte de pacote (lista de elementos) a que se refere; um evento pode reunir vários pacotes, e um pacote pode ser pago em mais de um evento. A trilha aplicável é [A3.20 trilha de medição: quantidade por pacote (preço unitário) ou eventos de pagamento (demais regimes)]."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.16"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-10"
          quando.aplica: "Usos U-06 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Serviço que não corresponde a um elemento próprio do modelo — camada de material (chapisco, emboço, reboco, pintura em parede multicamada), insumo ou serviço auxiliar de uma composição (argamassa de assentamento, formas, escoramento, andaimes) — não exige elemento adicional. Camada de material tem quantidade extraída do IfcMaterialLayerSet do elemento que a contém (espessura da camada e área da face, com as deduções declaradas), e sua execução é registrada na medição pela lista dos elementos em que foi executada (GlobalId), sem propriedade adicional no modelo. Insumo ou serviço auxiliar é medido com o pacote do elemento que o contém, pela composição de referência. A camada pode pertencer a pacote diferente do elemento que a contém; o vínculo é declarado no Apêndice F pelo material da camada, e o StatusExecucao do elemento refere-se ao seu próprio pacote. Quando o órgão quiser acompanhar a execução do revestimento no próprio modelo, exige no Apêndice C que ele seja modelado como elemento próprio (IfcCovering) ou exportado como parte da parede (IfcBuildingElementPart agregada ao IfcWall), com CodigoEAP e StatusExecucao; nesse caso, o Apêndice F indica se a quantidade vem da parede ou das partes, para que nada seja contado duas vezes. A exportação das camadas com espessura, ou dos revestimentos como elemento próprio ou parte, quando exigidos, é conferida no teste de interoperabilidade (RQ-9.09)."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.17"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "O boletim de medição lista, por CodigoEAP, os pacotes medidos e, em cada um, os itens da planilha correspondentes (preço unitário) ou os eventos de pagamento concluídos (demais regimes), com a quantidade ou o evento, o valor, a referência ao contêiner e à revisão do modelo em que o StatusExecucao foi atualizado e, para serviços de camada ou eventos parciais, a lista dos elementos (GlobalId) a que a medição se refere. A medição da execução física não aguarda aceite; a divergência entre o boletim e o modelo é tratada no RQ-12.02. A partir desses dados, a parte requerente pode apurar, por pacote e por grupo, o avanço físico e o valor previsto, medido e pago em cada data, em qualquer regime; o Anexo não impõe indicadores, impõe que os dados que os permitem existam e sejam consistentes."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.18
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.18"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_GEO"
          quando.aplica: "Ficha admite registros de campo georreferenciados."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando a ficha de aplicabilidade o admitir [A3.21 registros de campo digitais admitidos: fotografias, imagens 360°, vídeo, ortomosaico, nuvem de pontos], registros de campo georreferenciados podem integrar a evidência de execução e de medição, desde que carreguem data, autoria, localização, contrato, revisão do modelo de referência e vínculo ao elemento, ao pacote (CodigoEAP) ou ao marco a que se referem, e sejam publicados no CDE. Os registros complementam e não substituem a atualização do StatusExecucao nem a responsabilidade do fiscal que atesta o avanço físico; a vistoria remota, quando a fonte de recursos e o Termo de Referência a admitirem, apoia-se neles."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.01"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente designa, por ato próprio e antes da primeira entrega: o gestor do contrato; o fiscal técnico; e o responsável pela gestão da informação, que pode ser o próprio fiscal. Os nomes constam do ato de designação, não deste Anexo."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Sempre que houver Plano de Execução BIM (RQ-9.02), a parte fornecedora líder designa nele: o responsável técnico pela informação de cada disciplina ou frente, com ART ou RRT; e o coordenador BIM, responsável pela federação, pela compatibilização, pelo controle de qualidade e autoverificação e pela comunicação com a parte requerente, com ART ou RRT que inclua essa atividade. A função pode ser acumulada com a de responsável técnico de uma disciplina quando a carga e a qualificação o permitirem."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "null"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A responsabilidade pelo conteúdo da informação é da parte fornecedora líder até o aceite e permanece quanto a vícios ocultos nos termos do contrato. A verificação pela parte requerente não transfere essa responsabilidade."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.04"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Toda entrega formal passa por três tipos de verificação: A, verificação automatizada de esquema e de requisitos pelo IDS nacional do esquema declarado e das fases abrangidas ou, se o órgão adotar outro, pelo [A3.22 IDS aplicável]; G, verificação geométrica e de coordenação conforme a matriz de verificação (Apêndice G), com tolerâncias [A3.23 tolerâncias de interferência e posição]; T, análise técnica e documental pela equipe da parte requerente."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte fornecedora líder executa a verificação A antes de submeter e, quando a entrega envolver mais de uma disciplina, também a verificação G, anexando os relatórios correspondentes (relatório IDS, relatório de coordenação, ocorrências BCF abertas e fechadas). A parte requerente faz triagem antes da análise técnica: identificação conforme o capítulo 6, arquivos legíveis, relatórios de autoverificação presentes, vínculo ao plano de entregas (Apêndice D) e estado correto no CDE. Pacote que falhe na triagem é devolvido sem análise, e o prazo de verificação não se inicia."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.06"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente repete a verificação A com o mesmo IDS, diretamente ou por quem o Apêndice G indicar (apoio técnico ou, com MD-3, o financiador), pode amostrar a verificação G e realiza a verificação T, aplicando os critérios da seção 7 da ABNT NBR ISO 19650-4 (ambiente comum de dados, conformidade, continuidade, comunicação, consistência, completude). Resultado conforme na verificação A não comprova adequação técnica, normativa ou funcional; o aceite exige a verificação T. O resultado dos três tipos de verificação é registrado em relatório de verificação único por entrega, com identificação do contêiner e da revisão, data de submissão, resultado de cada tipo de verificação, não conformidades com o RQ violado, resultado final, prazo de reapresentação, se houver, responsável e data."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os critérios de aceite de cada entrega constam da matriz de verificação (Apêndice G), preenchida antes do início da produção. Nenhuma geometria, propriedade, classificação, documento, formato ou evidência constitui causa autônoma de rejeição se não decorrer de requisito identificável neste Anexo, nos apêndices preenchidos, no edital ou no contrato. Requisito novo ou alterado durante a execução é formalizado por registro de decisão e avaliado quanto a escopo, prazo, custo e aceite antes de ser exigido; quando afetar preço ou prazo, depende de aditivo."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O resultado da verificação é um de três: Conforme; Conforme com ressalvas, quando as não conformidades não impedem o uso da informação para a decisão daquele ponto, com lista de correções e prazo; Não conforme, com devolução. Cada não conformidade é classificada por severidade: bloqueante (impede o uso pretendido, a decisão, a medição ou o recebimento), maior (compromete requisito relevante, corrigível sem invalidar o pacote), menor (baixo impacto) ou observação (recomendação, sem caráter de não conformidade). Uma não conformidade bloqueante determina o resultado Não conforme; maiores e menores admitem Conforme com ressalvas. Cada ressalva tem identificação, responsável, prazo e comprovação da correção, registrados no CDE; ressalva não corrigida no prazo é não conformidade na entrega seguinte e não pode ser reaberta como nova ressalva; nenhuma ressalva relativa à informação exigida permanece aberta no recebimento definitivo. Os requisitos do capítulo 6 só admitem Conforme ou Não conforme."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As evidências da verificação (relatórios IDS, relatórios de coordenação, arquivos BCF, pareceres e listas de verificação) são registradas no CDE, vinculadas ao contêiner e à revisão verificados, e integram o processo administrativo."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.10"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente verifica em até [A2.26 prazo de verificação, em dias úteis] da submissão. A parte fornecedora líder reapresenta em até [A2.27 prazo de reapresentação, em dias úteis] da devolução. Reapresentações além de [A2.28 número máximo de reapresentações] por entrega configuram inexecução parcial, nos termos do Termo de Referência."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.11"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O aceite é ato formal do fiscal técnico, identificando contêiner, revisão e resultado, registrado no CDE e no processo administrativo. O aceite muda o estado do contêiner para Publicado (ABNT NBR ISO 19650-1) e é condição para a medição correspondente."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Decisões da parte requerente que alterem prazo, escopo ou conteúdo da informação (por exemplo, dispensa justificada de um item da matriz, mudança de fase, aceite com ressalvas) são registradas em registro de decisão, no modelo [A2.29 modelo de registro de decisão], publicado no CDE e referenciando o requisito afetado pelo seu identificador."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A medição das parcelas que correspondem a entregas de informação (projeto, modelo de execução, como construído) depende do aceite (RQ-11.11) dos contêineres previstos para o ponto de decisão correspondente no Apêndice D. Submeter uma entrega não gera direito a medição, e o início da etapa seguinte pressupõe a conclusão e a aprovação da anterior (Lei nº 14.133/2021, art. 46, § 6º); não há aceite tácito, salvo disposição expressa do contrato."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.02"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10a"
          quando.aplica: "Uso U-10 selecionado-sem o modificador MD-4."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando o acompanhamento da execução estiver ativado, a medição física segue a trilha do RQ-10.15 e o boletim do RQ-10.17. Divergência entre o boletim e o StatusExecucao dos elementos do pacote suspende a medição do pacote ou do evento até a correção; para camadas de material, a conferência é feita pela lista de elementos do boletim (RQ-10.16)."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.03"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Entregas aceitas com ressalvas (RQ-11.08) são medidas; a lista de correções e o prazo constam do relatório de verificação, e o não atendimento no prazo é tratado como não conformidade na medição seguinte."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.04"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_11-F5-F6"
          quando.aplica: "Fases F5–F6 abrangidas (uso U-11)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a fase de execução estiver abrangida e o uso U-11 for selecionado, o modelo é atualizado progressivamente durante a obra para refletir o executado, a cada marco [A2.30 marco de atualização do como construído], com StatusExecucao e DataConclusao, quando o acompanhamento da execução estiver ativado (RQ-10.14), e com a geometria e as propriedades alteradas em relação ao projeto."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_11-F5-F6"
          quando.aplica: "Fases F5–F6 abrangidas (uso U-11)."
          bimbr.ativo: "Não"
          bimbr.requisito: "A revisão final do como construído é entregue antes do recebimento definitivo, acompanhada de relatório de diferenças entre projeto e executado, por disciplina ou, quando houver EAP, por pacote, com referência às ocorrências BCF e aos registros de decisão que motivaram cada alteração."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O recebimento provisório do objeto, ou de etapa, pressupõe que todos os contêineres previstos no Apêndice D para aquele ponto estejam no estado Publicado no CDE. O recebimento definitivo pressupõe a entrega final do RQ-12.07 e, quando aplicável, o como construído do RQ-12.05 e a informação para operação do Apêndice I, verificada por amostragem conforme o Apêndice G e aceita com a participação da área que vai operar o ativo. Prazos e efeitos dos recebimentos são os do art. 140 da Lei nº 14.133/2021 e do Termo de Referência ou, na concessão e na parceria público-privada (OB-8), os do contrato de concessão."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A entrega final consolida, no CDE: todos os contêineres publicados, na última revisão (os IFC, quando houver); os documentos derivados; os arquivos de autoria, quando exigidos (RQ-6.04); os relatórios de extração (quando houver), de verificação e de aceite; os registros de decisão; a exportação do acervo do RQ-8.13, que já contém as ocorrências BCF e a trilha de auditoria; e, quando ativada a informação para operação, as instruções de atualização do modelo e dos dados (Apêndice I, linha Documentos). Antes do recebimento definitivo, a parte requerente confirma a abertura e a leitura do acervo exportado em visualizador de IFC independente do software de autoria e do CDE da contratação. Com o modificador MD-3, a entrega final é a evidência técnica da prestação de contas do instrumento de repasse, e o gestor do programa indica no Apêndice D quais contêineres a instruem."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.08"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente preserva o acervo da entrega final em formatos abertos, com os metadados do RQ-8.06, pelo prazo [A2.31 prazo de guarda, conforme tabela de temporalidade do órgão], em repositório institucional de sua responsabilidade."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os direitos autorais patrimoniais disponíveis sobre projetos, modelos e demais contêineres entregues são cedidos à parte requerente, sem limitação, no ato da contratação, conforme o art. 6º, IX, do Decreto nº 10.306/2020, mediante declaração da parte fornecedora líder. Órgãos não abrangidos pelo decreto definem a cessão ou a licença no Termo de Referência, assegurando no mínimo o uso, a reprodução e a atualização da informação para operação, manutenção e novas contratações sobre o mesmo ativo. Sigilo conforme o Termo de Referência e a legislação."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Casos omissos e dúvidas de interpretação deste Anexo são resolvidos pela parte requerente por registro de decisão (Apêndice J), respeitando a ordem de prevalência do RQ-1.03 e sem criar requisito novo fora das hipóteses de aditivo. Nova versão do Anexo Nacional BIM não altera contratos em curso; a adoção em contrato vigente depende de aditivo e de registro de decisão."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente declara na ficha de aplicabilidade o objeto da contratação [A2.02 OB-1 a OB-9], os modificadores aplicáveis [A2.03 MD-1 a MD-4, se houver] e o regime de execução [A2.04 regime do art. 46 da Lei nº 14.133/2021]. Os requisitos condicionais deste Anexo são ativados conforme o declarado; objeto não declarado impede a publicação do edital com este Anexo."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente identifica as decisões administrativas que a informação deve apoiar, entre: aprovação de cada fase abrangida; aprovação do orçamento de referência; medição; recebimento provisório e definitivo; transição para a operação; aceite de intervenção na operação; reversão ao poder concedente; e [A2.05 outras decisões do órgão, se houver]. Cada decisão é associada a um marco do plano de entregas (Apêndice D)."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo requisito de troca de informação exigido da parte fornecedora líder deve rastrear-se, na matriz de requisitos (Apêndice B), a uma decisão do RQ-4.02 e a um uso BIM selecionado no capítulo 5. Requisito sem essa ligação não é exigível."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente declara no inventário (Apêndice H), antes do edital, os recursos que fornece à parte fornecedora líder: modelos de referência ou do ativo, levantamentos, programa de necessidades, bibliotecas de objetos, padrões e modelos de documento, com versão e grau de confiabilidade (verificado, não verificado, indicativo). A parte fornecedora líder pode confiar no que é declarado verificado e deve conferir o restante."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : GP : MA ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD3"
          quando.aplica: "Modificador MD-3."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-3, a ficha de aplicabilidade identifica o gestor do programa, a mandatária ou agente financeiro, quando houver, e o ente executor, e declara o que cada um faz com a informação: definir requisitos, verificar por IDS (verificação A, por amostragem ou integral), receber entregas no próprio CDE, ou apenas ser informado. Os requisitos de interesse desses atores constam da ficha como requisitos da parte requerente, sem duplicidade de exigência à parte fornecedora líder (RQ-1.05). A verificação pela mandatária não transfere a ela a responsabilidade técnica pelo projeto, pelo orçamento ou pela execução."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_03-04"
          quando.aplica: "Objetos OB-3 e OB-4 (modelos fornecidos)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Nos objetos OB-3 e OB-4, os modelos que a parte requerente fornece devem cumprir o capítulo 6 e estar no estado Publicado no CDE antes da publicação do edital, com relatório de verificação automatizada anexo. Adaptações e atualizações feitas pela parte fornecedora líder são revisões próprias, com registro de decisão, sem alterar o contêiner fornecido."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD1"
          quando.aplica: "Modificador MD-1."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-1, a parte requerente declara na ficha se fornece levantamento das condições existentes (fase F0), com método, data, precisão e cobertura, ou se o levantamento faz parte do objeto contratado. Sem levantamento declarado, a parte fornecedora líder não responde por divergência entre o existente e o modelado."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.08"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_06"
          quando.aplica: "Objeto OB-6."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-6, a ficha de aplicabilidade e os Apêndices A a D, G e H estão completos no anteprojeto (contratação integrada) ou no projeto básico (contratação semi-integrada) que integra o edital, porque a parte fornecedora líder os usa para precificar o projeto que ainda vai elaborar. Alteração posterior desses apêndices é alteração do objeto."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_01"
          quando.aplica: "Objeto OB-1 ou levantamento incluído em outro objeto."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-1, ou quando o levantamento integrar outro objeto, a ficha declara a precisão exigida [A2.06 precisão posicional e dimensional], a cobertura [A2.07 o que se levanta: envoltória, interiores, redes, terreno] e o método admitido [A2.08 topografia, varredura a laser, fotogrametria, cadastro]. O produto é o modelo do existente conforme o capítulo 6 e o Apêndice C (fase F0), acompanhado de relatório de precisão e de proveniência; elementos não levantados são declarados como tal, e não inferidos."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_03"
          quando.aplica: "Objeto OB-3."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-3, a parte requerente declara os limites de alteração do projeto de referência [A2.09 o que pode e o que não pode ser alterado na adaptação]. A parte fornecedora líder registra toda alteração como revisão própria, com memorial de adaptação e registro de decisão, e responde pelo que alterou; o autor do projeto de referência permanece responsável pelo que não foi alterado. Elementos alterados recebem marcação declarada no Apêndice C do órgão. O modelo adaptado, em IFC e com o histórico das alterações, é devolvido a quem forneceu o projeto de referência e, quando houver, à mandatária, nos marcos do Apêndice D, para que a informação não se perca entre a referência, a adaptação, a execução e a análise."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.11"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_05"
          quando.aplica: "Objeto OB-5."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-5, a parte fornecedora líder produz, antes da execução de cada frente e como primeiro marco do Apêndice D, o modelo de execução em IFC a partir do projeto licitado, conforme o capítulo 6 e o Apêndice C na fase F4. A parte fornecedora líder responde pela fidelidade do modelo ao projeto licitado; divergência encontrada é ocorrência (BCF) resolvida pela parte requerente antes da execução, e não decisão da parte fornecedora líder. O modelo de execução aceito é a base do como construído (capítulo 12)."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.12"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_07"
          quando.aplica: "Objeto OB-7."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-7, o modelo do ativo fornecido (Apêndice H) ou produzido no início do contrato é a referência da operação. Cada intervenção que altere elemento, sistema ou espaço gera atualização do modelo e dos dados do Apêndice I, entregue no marco definido [A2.10 periodicidade ou evento de atualização] e aceita conforme o capítulo 11. No mesmo marco, a parte fornecedora líder confere por amostragem a correspondência entre o modelo, o sistema de manutenção do órgão e o ativo físico e corrige as divergências. A ABNT NBR ISO 19650-3 orienta o processo; a informação permanece do órgão e é entregue íntegra ao fim do contrato (RQ-12.07 e RQ-12.09)."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.13"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_08"
          quando.aplica: "Objeto OB-8."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-8, o poder concedente é a parte requerente. A informação de projeto, obra e operação é mantida durante todo o prazo conforme este Anexo, com auditoria da informação [A2.11 periodicidade da auditoria] e reversão, ao fim do contrato ou nos marcos previstos, de todos os contêineres em formato aberto, com o modelo do ativo atualizado e legível sem software da concessionária. A reversão da informação é condição do encerramento."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.14"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD1"
          quando.aplica: "Modificador MD-1."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-1, elementos existentes mantidos, existentes a demolir e novos são distinguidos por propriedade declarada no Apêndice C do órgão [A2.12 propriedade e valores, por exemplo: Existente, Demolir, Novo], e o modelo do existente não é alterado além do levantado."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD2"
          quando.aplica: "Modificador MD-2."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-2, a ficha designa quem federa os modelos dos lotes e mantém a origem comum [A2.13 parte requerente, gerenciadora (OB-9) ou lote líder]. Cada lote entrega conforme este Anexo e responde pelas interferências internas; interferências entre lotes são registradas como ocorrências do órgão e resolvidas por registro de decisão."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.16"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4"
          quando.aplica: "Modificador MD-4."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-4, a equipe própria do órgão assume as obrigações da parte fornecedora líder, inclusive o Plano de Execução BIM; a verificação e o aceite cabem a setor distinto do que produz. O Anexo é adotado por ato do órgão e vale como padrão interno. Não há medição para pagamento, recebimento contratual nem cessão de direitos: o aceite interno de cada fase e a entrega final (RQ-12.07) encerram a produção."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.17"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Antes de publicar o edital, a parte requerente declara na ficha de aplicabilidade as providências prévias que a habilitam a receber e verificar a informação: CDE operacional (RQ-8.01); equipe própria, financiador ou apoio contratado (OB-9) para as verificações A, G e T; procedimento de verificação definido e, convém, testado em modelo de exemplo; e capacitação da equipe de fiscalização na leitura de modelos e relatórios. Providência não atendida é registrada com prazo e responsável; a ausência de CDE operacional impede o recebimento da primeira entrega."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente seleciona na ficha de aplicabilidade os usos da lista nacional que se aplicam à contratação: [A2.14 usos selecionados U-01 a U-15]. Sempre que a contratação incluir produção de projeto, os usos U-03 a U-07 são obrigatórios nas fases abrangidas que correspondem ao momento de cada uso (seção 5.1). Essa regra é do próprio Anexo e está alinhada ao art. 4º do Decreto nº 10.306/2020."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Uso não selecionado não gera requisito, não é avaliado e não pode fundamentar rejeição. Os requisitos do capítulo 6 aplicam-se independentemente dos usos selecionados."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.03"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente pode declarar usos adicionais [A2.15 usos adicionais do órgão, se houver], cada um com: nome; definição em uma frase; fases em que se aplica; resultado esperado; evidência de verificação; requisitos de informação que ativa no Apêndice C. Uso adicional sem esses seis itens não é exigível."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada uso selecionado tem, na matriz de requisitos (Apêndice B), a decisão que apoia (RQ-4.02), o resultado esperado, o marco em que o resultado é entregue e a evidência de verificação (Apêndice G). O resultado é o critério de aceite do uso; a ferramenta que o produz é escolha da parte fornecedora líder (seção 3.2)."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A inclusão de uso após a publicação do edital só é admitida por aditivo, com revisão dos Apêndices B, C, D e G e do preço, quando couber."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os modelos devem ser entregues no formato IFC, conforme a ABNT NBR ISO 16739-1, no [A3.01 esquema IFC (hoje IFC4 ou IFC4X3_ADD2)] declarado na ficha de aplicabilidade, na versão vigente na data de publicação do edital, e confirmado no Plano de Execução BIM. O esquema declarado vale para toda a contratação; a mudança de esquema entre marcos é admitida quando prevista na ficha ou aprovada por registro de decisão (Apêndice J), com atualização do Plano de Execução BIM, do plano de entregas e do IDS aplicável, preservação das revisões anteriores e teste de que identificadores, propriedades e relações exigidos permanecem íntegros após a conversão."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada arquivo IFC deve ser válido contra o esquema declarado (sem erros de sintaxe nem de estrutura) antes de ser submetido. Pode ser usado qualquer validador de esquema IFC — por exemplo, o serviço de validação da buildingSMART ou verificador equivalente — e o relatório acompanha a entrega."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.03"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os modelos são entregues em um contêiner IFC por disciplina ou sistema, conforme a lista [A3.02 disciplinas e sistemas da contratação], contendo cada um apenas os elementos da sua disciplina. Subdivisão adicional (por edificação, bloco, zona ou fase) é admitida quando justificada no Plano de Execução BIM, mantidas a identificação do RQ-6.06, a origem comum, a ausência de duplicidade e a possibilidade de reunir e verificar os contêineres em conjunto."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Este Anexo não exige arquivos de autoria em formato nativo de software. Quando a parte requerente os requerer, o faz por requisito próprio do Termo de Referência, com justificativa formal (seção 3.2), sempre como complemento ao IFC e nunca em sua substituição; nesse caso, a versão do software acompanha o arquivo. A ausência de arquivo de autoria não afeta a verificação nem o aceite da informação, que se dão sobre o IFC."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os arquivos devem ser entregues sem senha, sem compactação proprietária e sem vínculo a arquivos externos não entregues. Os relatórios de verificação, coordenação e extração são entregues em formato legível sem software específico (PDF/A) e, quando registrarem ocorrências, também em BCF."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Conjunto mínimo de identificação, em cada contêiner IFC: na entidade IfcProject, o código do empreendimento em Name ([A3.03 código]), o nome em LongName e a fase em Phase, com o nome legível da fase abrangida (F0 a F7, por exemplo Projeto básico), sem concatenação de códigos; na entidade IfcSite, o endereço do empreendimento (país, UF, município, CEP, logradouro), no atributo SiteAddress (IfcPostalAddress) quando o esquema for IFC4 e no conjunto Pset_Address quando for IFC4X3_ADD2; na entidade IfcBuilding, o nome da edificação em LongName e o uso em Pset_BuildingCommon.OccupancyType; no esquema IFC4X3_ADD2, o tipo de intervenção em Pset_ProjectCommon.ProjectType (NEWBUILD, RENOVATION, MODIFICATION, REPAIR, OPERATIONMAINTENANCE); as partes requerente e fornecedora líder como atores (IfcActor com IfcOrganization, Identification = CNPJ), e, quando designados, o gestor e o fiscal do contrato e o responsável técnico de cada disciplina (IfcActor com IfcPerson, Identification = matrícula ou registro profissional, nunca CPF); o instrumento contratual (tipo e número) e o documento de responsabilidade técnica (ART ou RRT, com número) como IfcDocumentInformation associados ao IfcProject. A substituição do gestor ou do fiscal do contrato vale a partir da revisão seguinte de cada contêiner e não obriga a reemitir os já publicados. Sem código próprio do órgão, o código do empreendimento é o número do contrato ou, na falta dele, o do processo. Campo que não se aplica ao empreendimento fica vazio, sem N/A ou equivalente."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As informações de identificação do empreendimento devem ser idênticas em todos os contêineres do mesmo empreendimento e iguais às do modelo de referência fornecido pela parte requerente, quando houver. Quando o empreendimento tiver identificador no Cadastro Integrado de Projetos de Investimento (CIPI, ObrasGov), esse identificador é registrado no IfcProject, na propriedade IdentificadorCIPI do conjunto de propriedades da contratação, e como metadado do empreendimento no CDE (RQ-8.06); ele não substitui o código do empreendimento nem identifica contêineres."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.08"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A identificação vive dentro do modelo. O nome do arquivo segue a regra de nomenclatura [A3.04 regra de nomenclatura do órgão ou conforme BEP] e não substitui os campos do RQ-6.06."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo contêiner deve ter a hierarquia espacial IfcProject → IfcSite → IfcBuilding → IfcBuildingStorey, com um IfcSite por terreno e ao menos um IfcBuilding. Empreendimento com mais de uma edificação ou bloco pode usar um IfcBuilding para cada um ou um único IfcBuilding para o conjunto; a opção é declarada no Plano de Execução BIM e vale para todas as disciplinas. No segundo caso, o plano diz como cada bloco é identificado. Todo elemento físico deve estar contido em um pavimento (IfcBuildingStorey); elementos que atravessam pavimentos são contidos no pavimento em que se iniciam, e não são admitidos elementos fora da estrutura espacial."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.10"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os pavimentos devem ter Name conforme a convenção [A3.05 convenção de nomes de pavimento], idêntico em todas as disciplinas, e Elevation com a cota real do pavimento."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.11"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os ambientes devem ser modelados como IfcSpace, com: Name igual ao identificador único do ambiente no empreendimento (o número da planta); LongName igual à denominação; e o código de catálogo do tipo de ambiente do programa de necessidades registrado em ObjectType (local previsto pela ABNT NBR ISO 16739-1 para a categoria funcional do espaço) ou, quando o órgão já o mantiver como propriedade, na propriedade [A3.06 nome da propriedade de catálogo do órgão; sugestão CodigoAmbiente] do conjunto de propriedades da contratação, declarada na ficha de aplicabilidade. Referência: [A3.07 programa de necessidades e seu catálogo de ambientes]. Obrigatório nas fases indicadas no Apêndice C. Todo IfcSpace está contido em um pavimento e tem área e volume calculáveis a partir da geometria."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo elemento físico, todo IfcSpace e cada IfcBuilding recebem classificação pelo sistema de classificação da informação da construção declarado na ficha [A3.08 sistema de classificação adotado: nome e edição ou versão], nas tabelas que esse sistema destina, respectivamente, aos elementos da construção, aos espaços e aos tipos de edificação. A classificação é registrada como IfcClassificationReference (Identification = código; Name = termo) associada a IfcClassification com o nome e a edição do sistema, nas fases indicadas no Apêndice C. A correspondência entre entidade IFC, PredefinedType e classe do sistema adotado é fornecida pela parte requerente (Apêndice C, aba de correspondência, ou Apêndice H); código em propriedade de texto livre não vale como classificação."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.13"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O código de classificação de cada elemento é o da tabela de correspondência fornecida pela parte requerente (RQ-6.12). Quando o sistema não detalhar o elemento, admite-se o código do nível superior disponível, registrado no Plano de Execução BIM; a lacuna do sistema não é não conformidade da parte fornecedora líder."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.14"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O identificador global (GlobalId) de cada objeto deve permanecer o mesmo entre revisões do modelo enquanto o objeto for o mesmo. Um GlobalId novo só é admitido quando o objeto é de fato outro (substituído, dividido ou recriado), e a mudança consta do registro de revisão."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar quantitativos, orçamento, planejamento ou medição, cada elemento físico deve ter o conjunto de propriedades [A3.09 nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao] — nome próprio do órgão, sem o prefixo Pset_, reservado pela ABNT NBR ISO 16739-1 aos conjuntos do esquema — com a propriedade CodigoEAP (texto), contendo o código do pacote da estrutura analítica [A3.10 referência da EAP] a que o elemento pertence. Um elemento pertence a um único pacote."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.16"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Propriedades exigidas pela parte requerente além do RQ-6.15 devem estar listadas na matriz de nível de informação necessária (Apêndice C), com nome, tipo de dado, unidade e fase. Propriedade não listada não é exigível. Propriedade que já exista na ABNT NBR ISO 16739-1 é exigida no seu conjunto de origem (Pset_ ou Qto_), com o nome exato da norma; propriedade própria da parte requerente vai a conjunto com nome próprio, sem os prefixos Pset_ e Qto_, reservados aos conjuntos do esquema, nem prefixo reservado a normas brasileiras, e com nome sem espaços, acentos ou caracteres especiais."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.17"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As unidades do projeto devem ser as do Sistema Internacional: comprimento em [A3.11 metro ou milímetro], área em metro quadrado, volume em metro cúbico, declaradas em IfcUnitAssignment e iguais em todos os contêineres."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.18
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.18"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ G ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todos os contêineres do empreendimento compartilham a mesma origem e orientação de projeto. A parte requerente as define no inventário de recursos fornecidos (Apêndice H), por modelo de referência, levantamento topográfico, desenho ou texto que indique o ponto de origem, a cota de referência e a direção do norte. Na falta dessa definição, a parte fornecedora líder as fixa até a fase [A3.12 fase]. Em qualquer caso, ficam registradas no Plano de Execução BIM. A federação dos modelos não pode exigir deslocamento ou rotação."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.19
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.19"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O IfcSite deve conter as coordenadas geográficas do ponto de referência do terreno (RefLatitude, RefLongitude, RefElevation) no sistema geodésico SIRGAS 2000. Quando o esquema permitir, a correspondência entre a origem de projeto e o sistema de coordenadas projetadas deve ser registrada em IfcMapConversion e IfcProjectedCRS, com o código EPSG [A3.13 código EPSG da zona UTM]."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.20
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.20"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada elemento usa a entidade IFC e, quando o esquema prevê, o tipo predefinido (PredefinedType) correspondentes à sua função: uma parede não é modelada como laje, uma porta não é modelada como mobiliário. Não são admitidos elementos duplicados (mesma geometria e posição em um mesmo contêiner ou entre contêineres de disciplinas diferentes), salvo elementos de referência declarados no Plano de Execução BIM."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.21
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.21"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Elementos genéricos (IfcBuildingElementProxy e, no IFC4X3_ADD2, também IfcBuiltElement usado sem subtipo) só são admitidos quando o esquema não oferecer entidade adequada ao elemento. Cada uso é justificado e listado no Plano de Execução BIM, com a identificação dos elementos e a classificação, pelo sistema adotado, que supre a semântica ausente. O IDS lista os elementos genéricos do modelo; a parte requerente confere essa lista com o Plano de Execução BIM, e elemento genérico não listado é não conformidade."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada fase abrangida pela contratação (RQ-1.02) tem um marco de aceite de fase, no qual a totalidade da informação daquela fase é submetida para a decisão correspondente do RQ-4.02. A parte requerente pode fixar marcos intermediários [A2.16 marcos intermediários, se houver], declarados no plano de entregas (Apêndice D) antes do edital."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O plano de entregas (Apêndice D) lista, para cada marco: os contêineres a entregar; a disciplina ou sistema; o formato (RQ-6.01); a fase (RQ-6.06); a parte responsável; o estado esperado no CDE após o aceite; as dependências entre contêineres; e a referência aos critérios de verificação (Apêndice G). O plano é preenchido pela parte requerente antes do edital e detalhado pela parte fornecedora líder no Plano de Execução BIM sem alterar marcos nem conteúdo."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A entrega em cada marco é um pacote fechado: todos os contêineres listados para o marco, submetidos juntos no CDE, acompanhados dos relatórios de autoverificação (RQ-11.05) e de uma lista de conteúdo. Pacote com contêiner faltante ou relatório ausente não é recebido para verificação e o prazo de análise não se inicia."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O pacote de um marco de projeto contém, no mínimo: um contêiner IFC por disciplina (RQ-6.03); o modelo federado ou a instrução de federação (origem comum, RQ-6.18); o relatório de verificação IDS; o relatório de coordenação com as ocorrências BCF quando houver mais de uma disciplina; e os documentos derivados listados no Apêndice D para a fase (memoriais, quantitativos, orçamento, cronograma, conforme os usos selecionados)."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente estabelece no Termo de Referência o prazo de análise de cada pacote e o prazo de reapresentação (RQ-11.10), por marco e proporcionais ao tamanho do pacote. Alteração de marco, de conteúdo de pacote ou de prazo após a assinatura é registrada em registro de decisão (RQ-11.12) e refletida no Apêndice D e no Plano de Execução BIM, com nova revisão publicada no CDE."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A matriz de nível de informação necessária (Apêndice C) é a única fonte do que cada objeto deve conter em cada fase, em informação geométrica, alfanumérica e documentação, conforme a ISO 7817-1. A parte requerente adota a tabela nacional mínima e a amplia em [A2.17 ampliações do órgão ao Apêndice C, se houver]; não pode reduzi-la. A única exceção é a dispensa de um item para um marco específico, quando a fase não permitir produzi-lo (por exemplo, dado de fabricante antes da especificação do produto), por registro de decisão (RQ-11.12) que identifique o item e o marco."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "null"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Informação não exigida no Apêndice C para a fase não é avaliada e sua ausência não constitui não conformidade. Informação além da exigida é admitida, mas não pode contradizer a exigida nem comprometer a legibilidade do contêiner."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A informação exigida em uma fase é mantida e atualizada nas fases seguintes: o pacote de uma fase contém a informação das fases anteriores abrangidas, na versão vigente, de modo que o modelo de cada fase seja completo por si. Isso não significa copiar todo o acervo para a operação: o que passa à fase F7 é o que o Apêndice I seleciona, com rastreabilidade ao acervo preservado (RQ-12.08)."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os documentos derivados (desenhos, memoriais, planilhas, relatórios, imagens e vistas) são contêineres do plano de entregas, com a mesma fase e revisão do modelo de que derivam. Os desenhos seguem as normas brasileiras de representação da disciplina (para arquitetura, ABNT NBR 6492). Divergência entre documento derivado e modelo é não conformidade do critério de consistência (RQ-11.06)."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_14"
          quando.aplica: "Uso U-14 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando o uso U-14 for selecionado, a parte fornecedora líder entrega, junto com o modelo de cada fase abrangida, um registro dos riscos à saúde e à segurança que permanecem para a execução, a operação e a manutenção, estruturado conforme a ABNT NBR ISO 19650-6. Cada risco é vinculado ao elemento ou ao espaço do modelo (GlobalId), e o registro é atualizado no como construído e entregue a quem opera (Apêndice I)."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O CDE da contratação é fornecido e administrado por [A2.18 parte requerente (padrão) ou parte fornecedora líder, com as condições de acesso e de entrega do acervo]. A administração inclui a criação de credenciais, a definição de permissões e a guarda da trilha de auditoria. A verificação e o aceite ocorrem exclusivamente no CDE da contratação; o CDE interno da parte fornecedora líder, quando existir, serve à produção e não é usado pela parte requerente para fiscalizar. Quando o CDE da contratação for fornecido pela parte fornecedora líder, a mudança de estado para Publicado e Arquivado cabe à parte requerente, a trilha de auditoria e a exportação do acervo (RQ-8.07, RQ-8.13) são conferidas pela parte requerente a cada marco, e o acesso do órgão não cessa com o contrato antes da entrega final."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A solução adotada deve ser proporcional ao porte da contratação. Plataforma dedicada ou repositório controlado são admitidos, desde que garantam: estados da informação (RQ-8.04), permissões por papel (RQ-8.07), preservação de revisões (RQ-8.08) e trilha de auditoria (RQ-8.07). A solução é declarada na ficha de aplicabilidade e confirmada no Plano de Execução BIM."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Toda entrega formal de contêiner de informação ocorre no CDE. Contêiner enviado por outro meio (correio eletrônico, mídia física, link avulso) não é considerado entregue para fins de prazo, verificação, aceite ou medição."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.04"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O CDE da contratação opera com os quatro estados da informação da ABNT NBR ISO 19650-1 e da ABNT PR 1015: Em andamento (E), Compartilhado (C), Publicado (P) e Arquivado (A). Quando a plataforma usar rótulos próprios, a parte requerente declara na ficha de aplicabilidade a correspondência de cada rótulo com esses quatro estados [A2.19 correspondência dos rótulos da plataforma; estações internas de verificação, se houver]. Estações internas de verificação, se existirem, são subdivisões do estado Compartilhado e não criam estado novo. Cada contêiner tem, a qualquer momento, um único estado."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Transições: de Em andamento para Compartilhado, pela parte fornecedora líder, após a autoverificação e a autorização da submissão do RQ-11.05 (ABNT NBR ISO 19650-2, 5.7.2 e 5.7.3); de Compartilhado para Publicado, apenas pela parte requerente, no ato de aceite do RQ-11.11; para Arquivado, quando uma revisão posterior do mesmo contêiner for publicada ou ao encerramento (capítulo 12). Contêiner devolvido como não conforme retorna a Em andamento, com o resultado da verificação registrado no CDE, e é reapresentado como nova revisão (ABNT NBR ISO 19650-2, 5.7.4). O estado é um metadado do contêiner no CDE; quando a plataforma não tiver esse recurso, admite-se indicar o estado pela pasta, desde que o histórico da plataforma registre cada mudança (quem, quando e de qual estado para qual)."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada contêiner no CDE carrega, no mínimo, os metadados: estado; finalidade da emissão, que corresponde ao código de estado da ABNT NBR ISO 19650-1 (para informação, para coordenação, para aprovação, para execução, como construído); revisão; fase (mesma lista da seção 4.4); disciplina ou sistema (mesma lista do RQ-6.03); autor; data de submissão; e, quando aceito, data e responsável pelo aceite. O empreendimento carrega, como metadados de nível superior, o código do empreendimento, o tipo e o número do instrumento contratual e, quando houver, o identificador CIPI (RQ-6.07). A regra de nomenclatura de arquivos [A2.20 regra de nomenclatura de arquivos: a mesma do A3.04] é complementar e não dispensa os metadados; o nome do contêiner é estável ao longo da contratação, e a revisão é registrada como metadado, não no nome. Quando a plataforma não tiver campos de metadados, eles são registrados em lista de entregas mantida no próprio CDE, e a revisão pode constar do nome do arquivo."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O acesso ao CDE é concedido por papel (seção 4.1; RQ-11.01 e RQ-11.02), com credencial nominal por pessoa; credenciais compartilhadas não são admitidas, e a relação de papéis e permissões consta do Plano de Execução BIM. Órgãos de controle interno e externo recebem, a pedido e sem ônus, perfil de leitura sobre todo o acervo e a trilha de auditoria, inclusive quando o CDE não for da parte requerente. O CDE mantém trilha de auditoria de todas as ações sobre contêineres (envio, mudança de estado, download, exclusão lógica), com identificação de quem, o quê e quando, exportável em formato aberto a pedido de qualquer das partes."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Qualquer alteração em contêiner Compartilhado ou Publicado gera nova revisão. As revisões anteriores são preservadas, sem sobrescrita nem exclusão, e a sequência de revisões fica visível no CDE."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Ocorrências sobre os modelos (interferências, dúvidas, pendências, não conformidades da verificação automatizada (A) ou geométrica (G)) são registradas em formato BCF, referenciando o GlobalId dos elementos envolvidos, o contêiner e a revisão. O modelo não é retransmitido a cada ocorrência."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Comunicações formais que produzam efeito contratual (aprovação, devolução, aceite, alteração de prazo ou escopo) são registradas no CDE e no processo administrativo, com referência cruzada entre os dois registros."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.11"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada ocorrência BCF tem um responsável, um prazo e um estado (aberta, em tratamento, resolvida, fechada). O fechamento é ato de quem abriu a ocorrência ou da parte requerente."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O administrador do CDE mantém cópia de segurança do acervo com periodicidade [A2.21 periodicidade] e plano de continuidade em caso de indisponibilidade da plataforma, e declara na ficha [A2.22 localização da hospedagem dos dados e regime de transferência internacional, conforme a Lei nº 13.709/2018]. A parte requerente avalia, de forma proporcional e conforme a ABNT NBR ISO 19650-5, se o empreendimento contém informação sensível (segurança pública, instalações críticas) e, em caso positivo, declara na ficha de aplicabilidade as restrições de acesso e de compartilhamento. Dados pessoais são tratados conforme a Lei nº 13.709/2018 (LGPD)."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.13"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Ao encerramento do contrato, ou quando a parte requerente solicitar, o acervo completo do CDE é exportado em formatos abertos — contêineres em todas as revisões, metadados, ocorrências BCF e trilha de auditoria — e migrado para o repositório institucional da parte requerente preservando os metadados do RQ-8.06 e a relação entre revisões. A exportação integra a entrega final (RQ-12.07)."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_BEP"
          quando.aplica: "Ficha exige BEP pré-contratual."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando a ficha de aplicabilidade o exigir [A2.23 BEP pré-contratual exigido na proposta: sim / não], a proponente apresenta com a proposta o Plano de Execução BIM pré-contratual, com: abordagem para atender ao Anexo; equipe proposta e funções; capacidade e experiência em BIM; plano de mobilização; riscos identificados para a entrega da informação. Serve à análise de capacidade e ao entendimento dos requisitos (ABNT NBR ISO 19650-2, 5.3.2); só é pontuado se o edital assim dispuser, nos limites da Lei nº 14.133/2021."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Sempre que a contratação incluir produção de informação em BIM, a parte fornecedora líder entrega o Plano de Execução BIM pós-contratual no prazo fixado no Termo de Referência [A2.24 prazo de entrega do BEP], após a reunião de partida e antes da primeira entrega. O plano é aprovado pela parte requerente antes da primeira submissão; entrega feita sem BEP aprovado não é recebida."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Conteúdo mínimo do BEP pós-contratual (modelo no Apêndice E): identificação do contrato e do empreendimento (RQ-6.06); usos selecionados e resultados (cap. 5); equipe, com o responsável técnico de cada disciplina e o coordenador BIM (RQ-11.02); matriz de responsabilidades por contêiner; softwares e versões que a equipe usará e esquema IFC declarado (RQ-6.01), como informação, sem gerar requisito; origem de projeto e georreferenciamento (RQ-6.18, 6.19); plano de entregas detalhado por equipe, coerente com o Apêndice D; rotina de coordenação, federação e autoverificação (RQ-11.05); uso do CDE (cap. 8) e nomenclatura (RQ-6.08); riscos para a entrega da informação e respostas (ABNT NBR ISO 19650-2, 5.3.6); gestão de mudanças do próprio plano; treinamento previsto. A parte fornecedora líder declara no BEP os objetos, bibliotecas e componentes de terceiros com restrição de licença ou de uso; a entrega em IFC não pode depender deles para ser lida, verificada ou atualizada."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O BEP não altera, reduz nem condiciona requisito deste Anexo ou dos apêndices preenchidos. Onde o BEP divergir, prevalece o Anexo (RQ-1.03). A aprovação do BEP pela parte requerente não convalida divergência."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O BEP é atualizado sempre que mudar equipe, ferramenta, marco ou método relevante, com nova revisão publicada no CDE e comunicada à parte requerente. Mudança que afete marco ou conteúdo de pacote exige registro de decisão (RQ-11.12)."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.06"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A equipe da parte fornecedora líder inclui profissionais habilitados nas disciplinas do objeto, com ART ou RRT, e experiência em produção de informação em BIM demonstrada no BEP (Decreto nº 10.306/2020, art. 6º, VII e § 2º). A qualificação técnica exigível na licitação é a do edital, nos termos do art. 67 da Lei nº 14.133/2021; o BEP não a substitui nem a amplia."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_CDE"
          quando.aplica: "CDE fornecido pela parte fornecedora líder ou treinamento exigido na ficha."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando o CDE da contratação for fornecido pela parte fornecedora líder (RQ-8.01), ou quando a ficha o exigir [A2.25 treinamento da equipe do órgão: não exigido / exigido, com carga mínima], a parte fornecedora líder treina a equipe da parte requerente, sem ônus, no acesso ao CDE, na leitura dos modelos em visualizador de IFC e na leitura dos relatórios de verificação, com carga e momento definidos no BEP. O treinamento não inclui software de autoria."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente realiza reunião de partida com a parte fornecedora líder após a assinatura, com pauta mínima: leitura conjunta da ficha de aplicabilidade e dos apêndices preenchidos; entrega dos recursos do Apêndice H; acesso ao CDE; calendário de marcos; prazo e conteúdo do BEP. A ata é o primeiro registro publicado no CDE."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Antes da primeira entrega, a parte fornecedora líder executa teste de interoperabilidade: exporta amostra de cada disciplina em IFC no esquema declarado, com classificação, espaços e propriedades da contratação; executa o IDS do Anexo; submete no CDE com os metadados do RQ-8.06. O relatório do teste integra o BEP aprovado. Quando uma informação exigida não passar ao IFC, o relatório indica a causa (limitação da ferramenta, erro de configuração da exportação ou falta de classe adequada no esquema) e o tratamento adotado. Falha no teste é corrigida antes da primeira entrega, sem prorrogar marco."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os recursos fornecidos pela parte requerente e declarados verificados no Apêndice H (modelo de referência, bibliotecas com classificação e propriedades da contratação, modelos de documento) devem ser usados como fornecidos. A parte fornecedora líder comunica, na mobilização, inconsistência encontrada neles; a correção é da parte requerente e registrada em registro de decisão."

    - Indivíduo:
        nome: IDS_NAC_C-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "C-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Comum"
          bimbr.objeto: "Edificação"
          entidade.ifc: "IfcBuilding"
          tipo.ifc: "[ — ]"
          descrição: "Classe de tipo de edificação (tabela de edificações do sistema adotado) — um código por edificação"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Tipos de edificação"

    - Indivíduo:
        nome: IDS_NAC_C-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "C-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Comum"
          bimbr.objeto: "Ambiente"
          entidade.ifc: "IfcSpace"
          tipo.ifc: "[ — ]"
          descrição: "Classe de espaço (tabela de espaços do sistema adotado)"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Espaços"

    - Indivíduo:
        nome: IDS_NAC_A-01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-01"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Parede de vedação"
          entidade.ifc: "IfcWall"
          tipo.ifc: "[ STANDARD : PARTITIONING ]"
          descrição: "Parede"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-02"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Porta"
          entidade.ifc: "IfcDoor"
          tipo.ifc: "[ DOOR ]"
          descrição: "Portas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Janela"
          entidade.ifc: "IfcWindow"
          tipo.ifc: "[ WINDOW ]"
          descrição: "Janelas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-04"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Revestimento de piso"
          entidade.ifc: "IfcCovering"
          tipo.ifc: "[ FLOORING ]"
          descrição: "Revestimento de piso"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Forro"
          entidade.ifc: "IfcCovering"
          tipo.ifc: "[ CEILING ]"
          descrição: "Forros"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-06"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Revestimento de parede"
          entidade.ifc: "IfcCovering"
          tipo.ifc: "[ CLADDING ]"
          descrição: "Acabamento de parede"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-07"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Cobertura / telhado"
          entidade.ifc: "IfcRoof"
          tipo.ifc: "[ — ]"
          descrição: "Telhado"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-08"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Escada"
          entidade.ifc: "IfcStair"
          tipo.ifc: "[ — ]"
          descrição: "Escada"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-09"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Rampa"
          entidade.ifc: "IfcRamp"
          tipo.ifc: "[ — ]"
          descrição: "Rampa"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-10"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Guarda-corpo / corrimão"
          entidade.ifc: "IfcRailing"
          tipo.ifc: "[ GUARDRAIL : HANDRAIL ]"
          descrição: "Guarda-corpo · Corrimão"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-11"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Aparelho sanitário"
          entidade.ifc: "IfcSanitaryTerminal"
          tipo.ifc: "[ WASHHANDBASIN : TOILETPAN : SINK : SHOWER ]"
          descrição: "Elementos terminais em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-01"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Fundação direta (sapata, bloco, radier)"
          entidade.ifc: "IfcFooting"
          tipo.ifc: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          descrição: "Sapata · Bloco de fundação · Radier"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-02"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Estaca"
          entidade.ifc: "IfcPile"
          tipo.ifc: "[ — ]"
          descrição: "Estaca"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Pilar"
          entidade.ifc: "IfcColumn"
          tipo.ifc: "[ COLUMN ]"
          descrição: "Pilar"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-04"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Viga"
          entidade.ifc: "IfcBeam"
          tipo.ifc: "[ BEAM ]"
          descrição: "Viga"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Laje"
          entidade.ifc: "IfcSlab"
          tipo.ifc: "[ FLOOR : ROOF : BASESLAB ]"
          descrição: "Laje"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-06"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Parede estrutural"
          entidade.ifc: "IfcWall"
          tipo.ifc: "[ STANDARD : SHEAR ]"
          descrição: "Parede"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-01"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Tubulação de água"
          entidade.ifc: "IfcPipeSegment"
          tipo.ifc: "[ RIGIDSEGMENT ]"
          descrição: "Elementos distribuidores em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-02"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Conexão hidráulica"
          entidade.ifc: "IfcPipeFitting"
          tipo.ifc: "[ — ]"
          descrição: "Elementos conectores em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Registro / válvula"
          entidade.ifc: "IfcValve"
          tipo.ifc: "[ — ]"
          descrição: "Elementos controladores de fluxo em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-04"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Reservatório"
          entidade.ifc: "IfcTank"
          tipo.ifc: "[ STORAGE ]"
          descrição: "Elementos para reservação de água potável"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Tubulação de esgoto / pluvial"
          entidade.ifc: "IfcPipeSegment"
          tipo.ifc: "[ RIGIDSEGMENT : GUTTER ]"
          descrição: "Elementos distribuidores em instalações sanitárias · Esgotamento de águas pluviais"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-06"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Caixa de inspeção / gordura / passagem"
          entidade.ifc: "IfcDistributionChamberElement"
          tipo.ifc: "[ INSPECTIONCHAMBER : TRENCH : SUMP ]"
          descrição: "Elementos de inspeção de instalações sanitárias"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-07"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Quadro de distribuição"
          entidade.ifc: "IfcElectricDistributionBoard"
          tipo.ifc: "[ DISTRIBUTIONBOARD : CONSUMERUNIT ]"
          descrição: "Quadro de distribuição residencial · Painel geral de baixa tensão"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-08"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Disjuntor / dispositivo de proteção"
          entidade.ifc: "IfcProtectiveDevice"
          tipo.ifc: "[ CIRCUITBREAKER : RESIDUALCURRENTCIRCUITBREAKER ]"
          descrição: "Disjuntores"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-09"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Eletroduto / eletrocalha"
          entidade.ifc: "IfcCableCarrierSegment"
          tipo.ifc: "[ CONDUITSEGMENT : CABLETRAYSEGMENT ]"
          descrição: "Condutos"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-10"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Circuito / condutor"
          entidade.ifc: "IfcCableSegment"
          tipo.ifc: "[ CABLESEGMENT : CONDUCTORSEGMENT ]"
          descrição: "Circuitos · Elementos condutores de corrente"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-11"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Tomada"
          entidade.ifc: "IfcOutlet"
          tipo.ifc: "[ POWEROUTLET : DATAOUTLET ]"
          descrição: "Elementos para o fornecimento de corrente"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-12"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Interruptor"
          entidade.ifc: "IfcSwitchingDevice"
          tipo.ifc: "[ TOGGLESWITCH ]"
          descrição: "Interruptores"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-13"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Luminária"
          entidade.ifc: "IfcLightFixture"
          tipo.ifc: "[ POINTSOURCE : DIRECTIONSOURCE ]"
          descrição: "Elementos de iluminação de uso geral · Iluminação de emergência"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-14"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Equipamento de climatização"
          entidade.ifc: "IfcUnitaryEquipment"
          tipo.ifc: "[ SPLITSYSTEM : AIRCONDITIONINGUNIT ]"
          descrição: "Elementos de expansão direta – unidades compactas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-15"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Duto de ar"
          entidade.ifc: "IfcDuctSegment"
          tipo.ifc: "[ RIGIDSEGMENT ]"
          descrição: "Duto rígido · Duto de ar de exaustão"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-16"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Difusor / grelha"
          entidade.ifc: "IfcAirTerminal"
          tipo.ifc: "[ DIFFUSER : GRILLE : REGISTER ]"
          descrição: "Elementos para difusão de ar"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-17"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Hidrante / extintor"
          entidade.ifc: "IfcFireSuppressionTerminal"
          tipo.ifc: "[ HOSEREEL : FIREHYDRANT ]"
          descrição: "Elementos para controle de crescimento e supressão de incêndio"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-18
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-18"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Detector / alarme / sinalização de emergência"
          entidade.ifc: "IfcSensor / IfcAlarm"
          tipo.ifc: "[ SMOKESENSOR : BELL : LIGHT ]"
          descrição: "Detecção de incêndio · Alerta de incêndio"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-19
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-19"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "SPDA (captação, descida, aterramento)"
          entidade.ifc: "IfcCableSegment / IfcJunctionBox"
          tipo.ifc: "[ — ]"
          descrição: "Elementos de sistemas de proteção a descargas atmosféricas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_BEP
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Ficha exige BEP pré-contratual ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_CDE
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ CDE fornecido pela parte fornecedora líder ou treinamento exigido na ficha ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_GEO
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Ficha admite registros de campo georreferenciados ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD1
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-1 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD2
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-2 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD3
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-3 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD3-T
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-3 Recursos de transferência ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD4
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-4 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD4-Sem
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ MD-4 Sem Modificador ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_01
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-1 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_03
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-3 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_03-04
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-3 : OB-4 modelos fornecidos ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_05
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-5 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_06
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-6 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_07
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-7 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_08
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-8 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_Sempre
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Sempre ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_Sempre-A
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Sempre - valor no Apêndice A ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 Selecionado ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06-08-09-10
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 : U-08 : U-09 : U-10 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06-10
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 : U-10 Selecionados ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06-F
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 Selecionado Apêndice F preenchido]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_08
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-08 Selecionado ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_08-09
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-08 : U09 Selecionados ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_10
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-10 Selecionado ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_10a
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-10 Selecionado-sem modificador MD-4 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_11-F5-F6
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-11 : F5 : F6 abrangidas ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_14
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-14 Selecionado ]"

    - Indivíduo:
        nome: Extinto
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "EX"
          descrição: "Declara que a espécie está extinta (EX) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Extinto.na.Natureza
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "EW"
          descrição: "Declara que a espécie está extinta na natureza (EW) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Criticamente.em.Perigo
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "CR"
          descrição: "Declara que a espécie está criticamente em perigo (CR) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Em.Perigo
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "EN"
          descrição: "Declara que a espécie está em perigo (EN) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Vulnerável
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "VU"
          descrição: "Declara que a espécie está vulnerável (VU) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Quase.Ameaçado
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "NT"
          descrição: "Declara que a espécie está quase ameaçada (NT) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Dependente.de.Conservação
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "CD"
          descrição: "Declara que a espécie é dependente de conservação (CD) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pouco.Preocupante
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "LC"
          descrição: "Declara que a ameaça de extinção da espécie é pouco preocupante (LC) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Dados.Deficientes
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "DD"
          descrição: "Declara que há dados deficientes (DD) para verificar o perigo de extinção da espécie de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Não.Avaliado
        classe: Conservação.Vegetal
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          código: "NE"
          descrição: "Declara que o perigo de extinção da espécie não foi avaliado (NE) de acordo com a Lista Vermelha da União Internacional para a Conservação da Natureza e dos Recursos Naturais (IUCN) das espécies ameaçadas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: CC.005
        classe: Crédito.de.Carbono
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          co2.acreditado: "0.5"
          descrição: "Crédito de cabono por 5 toneladas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 0P.50.90.09 : 0P.50.90.10 ]"

    - Indivíduo:
        nome: CC.010
        classe: Crédito.de.Carbono
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          co2.acreditado: "10.0"
          descrição: "Crédito de cabono por 10 toneladas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 0P.50.90.09 : 0P.50.90.10 ]"

    - Indivíduo:
        nome: CC.100
        classe: Crédito.de.Carbono
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          co2.acreditado: "100.0"
          descrição: "Crédito de cabono por 100 toneladas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 0P.50.90.09 : 0P.50.90.10 ]"

    - Indivíduo:
        nome: TCC.FL.2025.00001
        classe: Certificado.de.Carbono
        Fatos:
          é.co2.acreditado: "CC.005"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          co2.título: "TCC.FL.2025.0001"
          descrição: "Título de crédito de Carbono emitido pelo INCC, de projeto florestal n° 1 do ano 2025."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 0P.50.90.09 : 0P.50.90.10 ]"

    - Indivíduo:
        nome: TCC.FL.2025.00002
        classe: Certificado.de.Carbono
        Fatos:
          é.co2.acreditado: "CC.010"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          co2.título: "TCC.FL.2025.0002"
          descrição: "Título de crédito de Carbono emitido pelo INCC, de projeto florestal n° 2 do ano 2025."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 0P.50.90.09 : 0P.50.90.10 ]"

    - Indivíduo:
        nome: TCC.FL.2025.00003
        classe: Certificado.de.Carbono
        Fatos:
          é.co2.acreditado: "CC.100"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          co2.título: "TCC.FL.2025.0003"
          descrição: "Título de crédito de Carbono emitido pelo INCC, de projeto florestal n° 3 do ano 2025."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 0P.50.90.09 : 0P.50.90.10 ]"

    - Indivíduo:
        nome: Fungos
        classe: Fungo
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Refere se ao conjunto do reino Fungi. Incluem cogumelos, bolores e leveduras. São heterotróficos, ou seja, não fazem fotossíntese e obtêm energia por decomposição"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Briófita
        classe: Divisão.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Plantas pequenas e simples, sem vasos condutores, como musgos e hepáticas. Vivem em ambientes úmidos e não produzem sementes nem flores. São as plantas terrestres mais primitivas, importantes para a retenção de água no solo e como indicadores ambientais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Angiosperma
        classe: Divisão.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Plantas que produzem flores e frutos com sementes. Representam o grupo mais diverso do Reino Plantae, incluindo árvores, arbustos, ervas e gramíneas. Exemplos: roseiras, mangueiras, milho"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Gimnosperma
        classe: Divisão.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Plantas que produzem sementes nuas, ou seja, não envoltas por frutos. Não têm flores. Exemplos: pinheiros e ciprestes"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Licófita
        classe: Divisão.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Plantas vasculares primitivas, com vasos condutores, mas sem sementes. São semelhantes às samambaias, mas com estrutura mais simples. Exemplo: Selaginella"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Samambaia
        classe: Divisão.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Plantas chamadas de pteridófitas. São plantas vasculares que não produzem sementes. Reproduzem se por esporos e têm folhas geralmente grandes e recortadas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Liliopsida
        classe: Classe.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Sementes com um cotilédone. Folhas com nervuras paralelas, com raízes geralmente fasciculadas (cabeleiras) flores com peças florais em múltiplos de 3. Exemplos: gramíneas, orquídeas, palmeiras, lírios. Muitas espécies são cultivadas para alimentação (como arroz, milho e trigo) ou ornamentação"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Magnoliopsida
        classe: Classe.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Sementes com dois cotilédones. Folhas com nervuras reticuladas (em rede). Raízes geralmente pivotantes (com raiz principal). Flores com peças florais em múltiplos de 4 ou 5. Exemplo de plantas: feijão, soja, girassol, roseiras. Importância: Inclui grande parte das plantas alimentícias, medicinais e ornamentais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pinopsida
        classe: Classe.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Sementes nuas e sem frutos. Folhas geralmente aciculadas (em forma de agulha). Presença de estróbilos (cones) como estruturas reprodutivas. Exemplo de plantas: pinheiros, ciprestes, araucárias. Importância: Muitas espécies são utilizadas na produção de madeira, papel e resinas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Aquifoliales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui cinco famílias. A mais conhecida é a Aquifoliaceae, que inclui o gênero Ilex (os azevinhos). As espécies dessa ordem são majoritariamente arbustos ou árvores pequenas, com folhas coriáceas e frutos do tipo drupa."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Arecales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui as palmeiras. São monocotiledôneas lenhosas com folhas grandes e inflorescências protegidas por espatas. Produzem frutos como coco, palmito e tâmaras"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Asparagales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui herbáceas como lírios, cebolas, alhos e orquídeas. Possuem flores com seis tépalas e sementes com fitomelanina. É a segunda ordem mais importante economicamente entre as monocotiledôneas."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Asterales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui a família Asteraceae, a maior entre as angiospermas. Suas flores são compostas em capítulos, como girassol, margarida e camomila. Importantes para polinizadores e medicina"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Boraginales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui ervas, arbustos e árvores com folhas alternas e flores vistosas, muitas vezes dispostas em inflorescências escorpioides. A família mais representativa é Boraginaceae, conhecida por espécies como o 'confrei' e o 'não te esqueças de mim'"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Brassicales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui mais de 4.000 espécies, muitas delas com importância econômica, como couve, mostarda, papaia e moringa. Uma característica de esta ordem é a produção de compostos de glucosinolato, conhecidos como 'óleos de mostarda'"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Caryophyllales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui diversas plantas como beterraba, cactos e amaranto. Muitas têm pigmentos betalaínicos em vez de antocianinas. Adaptadas a ambientes áridos e salinos"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Celastrales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui arbustos e árvores como Celastraceae. Possuem folhas simples, frutos cápsulas ou drupas, e são comuns em florestas tropicais e temperadas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cucurbitales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui trepadeiras e herbáceas com flores unissexuais, pentâmeras como as abóbora, melancia e begônias. Muitas são trepadeiras com frutos comestíveis ou flores ornamentais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ericales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui plantas como chá (Camellia), mirtilo, azaleia e caju. Muitas têm folhas coriáceas e flores vistosas. Importantes na horticultura e alimentação"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Fabales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui as leguminosas (Fabaceae), como feijão, soja e ervilha. Fixam nitrogênio no solo por simbiose com bactérias. Frutos em forma de vagem"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Gentianales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui famílias como Apocynaceae e Rubiaceae. Muitas espécies têm látex e flores vistosas. Algumas são medicinais, como a quina e o jasmim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Lamiales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui plantas como lavanda, alecrim, manjericão e ipê. Muitas têm folhas aromáticas e flores bilabiadas. Importantes na culinária e paisagismo"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Laurales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui árvores aromáticas como canela e louro (Lauraceae). Possuem folhas simples e flores pequenas. Comuns em florestas tropicais úmidas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Lecythidales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui árvores tropicais como a castanheira-do-pará. Árvores de grande porte, arbustos ou lianas com folhas simples, alternas, geralmente sem estípulas. nervação peninérvea. Flores grandes, vistosas, bissexuais, com simetria radial ou bilateral. inflorescências racemosas ou paniculadas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Magnoliales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui flores grandes e numerosas peças florais como magnólias e anonáceas. Representa formas primitivas de angiospermas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Malpighiales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Malvales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui plantas com flores vistosas, geralmente com pétalas livres e estames numerosos. Muitas possuem mucilagem e tricomas estrelados (hibiscos, algodoeiros), Bombacaceae (baobás), Sterculiaceae. Têm importância econômica para a produção de fibras (algodão), madeira, e óleos. São ornamentais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Myrtales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui flores geralmente com ovário ínfero, hipanto bem desenvolvido, estames numerosos. Folhas simples e aromáticas (goiaba, eucalipto, cravo da índia), Melastomataceae, Onagraceae. Frutas tropicais, óleos essenciais, madeira"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pandanales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui cinco famílias botânicas, com espécies que vão de ervas saprófitas a árvores tropicais, distribuídas principalmente em regiões pantropicais. Ela é reconhecida por sistemas modernos de classificação como o APG III e inclui plantas com grande diversidade morfológica e ecológica."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pinales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui as coníferas, plantas gimnospermas com folhas aciculares ou escamiformes, sementes nuas em cones (pinheiros e ciprestes). Madeira, resinas, papel, paisagismo"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Poales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui plantas monocotiledôneas de famílias como Poaceae (gramíneas), Bromeliaceae (bromélias) e Cyperaceae (cipós e juncos). Reúne cerca de 20 mil espécies distribuídas em 16 famílias reconhecidas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Proteales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui plantas com flor que reúne famílias botânicas distintas, como Proteaceae, Platanaceae, Nelumbonaceae e Sabiaceae, com ampla distribuição geográfica e diversidade morfológica"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Rosales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui diversidade morfológica de flores geralmente com cinco pétalas, folhas compostas ou simples (rosas, maçãs, morangos, figueiras, amoreiras). Frutas, ornamentais, madeira"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Santalales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui muitas espécies de hemiparasitas, com raízes modificadas para absorver nutrientes de outras plantas. Flores pequenas e pouco vistosas (sândalo e ervas de passarinho). Óleos aromáticos, ornamentais, ecologia de parasitismo vegetal"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sapindales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui árvores e arbustos com folhas compostas, flores pequenas, muitas vezes com disco nectarífero. Frutos variados (lichia, guaraná, laranja, limão, manga, caju). Frutas tropicais, óleos essenciais, madeira"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Solanales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui cerca de 5 famílias botânicas. Flores bissexuais com cinco pétalas fundidas (corola simpétala), folhas alternas ou opostas, geralmente simples e sem estípulas. Frutos variados, como bagas, cápsulas ou drupas. Floema interno e sementes com testa lisa. Simetria floral geralmente radial (actinomorfa), podendo ser ligeiramente bilateral (zigomorfa)"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Zingiberales
        classe: Ordem.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Inclui flores vistosas, simétricas, com labelo como o gengibre, cúrcuma, helicônia. São plantas tropicais com rizomas aromáticos e flores atrativas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Anacardiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui muitas espécies de hemiparasitas, com raízes modificadas para absorver nutrientes de outras plantas. Flores pequenas e pouco vistosas (sândalo e ervas de passarinho). Óleos aromáticos, ornamentais, ecologia de parasitismo vegetal. Frutíferas tropicais, muitas com resina aromática"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Annonaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui flores grandes e numerosas peças florais. Representa formas primitivas de angiospermas. Plantas tropicais, com folhas aromáticas e frutos comestíveis"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Apocynaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e lianas"
          descrição: "Inclui muitas espécies que têm látex e flores vistosas. Algumas são medicinais, como a quina e o jasmim Látex branco, flores vistosas, algumas tóxicas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Aquifoliaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui árvores e arbustos dioicos, com folhas coriáceas e frutos do tipo drupa. Seu gênero mais representativo é Ilex, que inclui a erva-mate (Ilex paraguariensis) e o azevinho europeu (Ilex aquifolium)."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Araucariaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Árvores coníferas"
          descrição: "Inclui as coníferas, plantas gimnospermas com folhas aciculares ou escamiformes, sementes nuas em cones (pinheiros e ciprestes). Madeira, resinas, papel, paisagismo. Coníferas tropicais, gimnospermas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Arecaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Palmeiras"
          descrição: "Inclui as palmeiras. São monocotiledôneas lenhosas com folhas grandes e inflorescências protegidas por espatas. Produzem frutos como coco, palmito e tâmaras. Palmeiras com folhas em leque ou pena"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Asparagaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, ervas e lianas"
          descrição: "Inclui plantas da ordem de monocotiledôneas herbáceas como lírios, cebolas, alhos e orquídeas. Possuem flores com seis pétalas e sementes com fitomelanina. É a segunda ordem mais importante economicamente entre as monocotiledôneas. Herbáceas e suculentas, são resistentes à seca"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Asteraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e ervas"
          descrição: "Inclui a família Asteraceae, a maior entre as angiospermas. Suas flores são compostas em capítulos, como girassol, margarida e camomila. Importantes para polinizadores e medicina Maior família de angiospermas, flores compostas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Begoniaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui herbáceas ornamentais com folhas assimétricas e flores pequenas como as begonias"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bignoniaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e lianas"
          descrição: "Inclui plantas como lavanda, alecrim, manjericão e ipê. Muitas têm folhas aromáticas e flores bilabiadas. Importantes na culinária e paisagismo Flores tubulares, muito usadas em paisagismo"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Boraginaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores, ervas e trepadeiras"
          descrição: "Inclui cerca de 200 gêneros e mais de 2.600 espécies de ervas, arbustos, árvores e trepadeiras, com destaque para flores vistosas e inflorescências escorpioides"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Burseraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui árvores e arbustos ricos em resinas aromáticas, como a mirra e o olíbano"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cactaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Cacto"
          descrição: "Inclui plantas suculentas adaptadas a ambientes áridos, conhecidas por seus caules espinhosos e capacidade de armazenar água"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Calophyllaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Tropicais, madeira e óleos medicinais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Caryocaraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Árvores"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Frutos oleaginosos, madeira densa"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Celastraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui arbusto e árvores como Celastraceae. Possuem folhas simples, frutos cápsulas ou drupas, e são comuns em florestas tropicais e temperadas Frutos coloridos, folhas simples"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Chrysobalanaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Tropicais, frutos comestíveis"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Clusiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Látex amarelo, frutos tropicais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Combretaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui flores geralmente com ovário ínfero, hipanto bem desenvolvido, estames numerosos. Folhas simples e aromáticas (goiaba, eucalipto, cravo da índia), Melastomataceae, Onagraceae. Frutas tropicais, óleos essenciais, madeira. Folhas opostas, frutos secos ou drupas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Erythroxylaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Tropicais, algumas com alcaloides"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Euphorbiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e ervas suculentas"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Látex, diversidade morfológica"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Fabaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores, ervas e lianas"
          descrição: "Inclui as leguminosas (Fabaceae), como feijão, soja e ervilha. Fixam nitrogênio no solo por simbiose com bactérias. Frutos em forma de vagem Leguminosas fixadoras de nitrogênio"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Heliconiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e ervas"
          descrição: "Inclui herbáceas tropicais com folhas grandes e com inflorescências vistosas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Hypericaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e ervas"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Flores pequenas, algumas medicinais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Lauraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui árvores aromáticas como canela e louro (Lauraceae). Possuem folhas simples e flores pequenas. Comuns em florestas tropicais úmidas. Folhas aromáticas, madeira nobre"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Lecythidaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Árvores"
          descrição: "Inclui plantas como chá (Camellia), mirtilo, azaleia e caju. Muitas têm folhas coriáceas e flores vistosas. Importantes na horticultura e alimentação Frutos grandes, madeira densa"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Lythraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e ervas"
          descrição: "Inclui flores geralmente com ovário ínfero, hipanto bem desenvolvido, estames numerosos. Folhas simples e aromáticas (goiaba, eucalipto, cravo da índia), Melastomataceae, Onagraceae. Frutas tropicais, óleos essenciais, madeira. Flores vistosas, folhas simples"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Magnoliaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e lianas"
          descrição: "Inclui árvores e arbustos reconhecidos por suas flores grandes, aromáticas e estrutura floral primitiva. Inclui gêneros como Magnolia e Liriodendron"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Malpighiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e lianas"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Frutos com asas, flores com glândulas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Malvaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e ervas"
          descrição: "Inclui plantas com flores vistosas, geralmente com pétalas livres e estames numerosos. Muitas possuem mucilagem e tricomas estrelados.  (hibiscos, algodoeiros), Bombacaceae (baobás), Sterculiaceae. Importância econômica: Produção de fibras (algodão), madeira, óleos e ornamentais. Frutos secos, flores vistosas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Melastomataceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e ervas"
          descrição: "Inclui flores geralmente com ovário ínfero, hipanto bem desenvolvido, estames numerosos. Folhas simples e aromáticas (goiaba, eucalipto, cravo da índia), Melastomataceae, Onagraceae. Frutas tropicais, óleos essenciais, madeira. Nervuras paralelas nas folhas, flores coloridas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Meliaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Árvores"
          descrição: "Inclui árvores e arbusto com folhas compostas, flores pequenas, muitas vezes com disco nectarífero. Frutos variados (lichia, guaraná, laranja, limão, manga, caju). Frutas tropicais, óleos essenciais, madeira. Madeira nobre, folhas compostas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Moraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e ervas"
          descrição: "Inclui diversidade morfológica de flores geralmente com cinco pétalas, folhas compostas ou simples (rosas, maçãs, morangos, figueiras, amoreiras). Frutas, ornamentais, madeira. Frutos grandes, látex branco"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Myrtaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui flores geralmente com ovário ínfero, hipanto bem desenvolvido, estames numerosos. Folhas simples e aromáticas (goiaba, eucalipto, cravo da índia), Melastomataceae, Onagraceae. Frutas tropicais, óleos essenciais, madeira. Folhas aromáticas, frutos comestíveis"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Nyctaginaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui trepadeiras ornamentais com brácteas coloridas como os bougainvilles que são amplamente usados em paisagismo urbano e rural"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Oleaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui árvores, arbustos e lianas de espécies conhecidas como oliveiras, jasmins e lilases"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Opiliaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui muitas espécies com raízes modificadas para absorver nutrientes de outras plantas. Flores pequenas e pouco vistosas (sândalo e ervas de passarinho). Óleos aromáticos, ornamentais, ecologia de parasitismo vegetal"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Orchidaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui muitas espécies epífitas, terrestres com flores complexas de simetria bilateral"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Passifloraceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, ervas e lianas"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Flores exóticas, frutos comestíveis"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Phytolaccaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e ervas"
          descrição: "Inclui diversas plantas como beterraba, cactos e amaranto. Muitas têm pigmentos betalaínicos em vez de antocianinas. Adaptadas a ambientes áridos e salinos Ervas com pigmentos intensos"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Platanaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Ervas e trepadeiras"
          descrição: "Inclui árvores caducifólias de grande porte, conhecidas por seus troncos descamantes e folhas palmadas. O gênero principal é Platanus, amplamente cultivado em regiões temperadas como árvore ornamental"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Poaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Ervas e trepadeiras"
          descrição: "inclui gramíneas, como trigo, milho, arroz e gramas ornamentais. Desempenha papel vital na alimentação, paisagismo e ecossistemas naturais"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Polygonaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Ervas e trepadeiras"
          descrição: "Inclui diversas plantas como beterraba, cactos e amaranto. Muitas têm pigmentos betalaínicos em vez de antocianinas. Adaptadas a ambientes áridos e salinos Folhas alternas, caules articulados"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Rubiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e ervas"
          descrição: "Inclui famílias como Apocynaceae e Rubiaceae. Muitas espécies têm látex e flores vistosas. Algumas são medicinais, como a quina e o jasmim Folhas opostas, flores pequenas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Rutaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui árvores e arbusto com folhas compostas, flores pequenas, muitas vezes com disco nectarífero. Frutos variados (lichia, guaraná, laranja, limão, manga, caju). Frutas tropicais, óleos essenciais, madeira. Frutas cítricas, folhas aromáticas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Salicaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos e árvores"
          descrição: "Inclui Euphorbiaceae, Clusiaceae, Passifloraceae e outras. Grande diversidade morfológica e ecológica Folhas simples, flores sem pétalas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sapindaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, árvores e lianas"
          descrição: "Inclui árvores e arbusto com folhas compostas, flores pequenas, muitas vezes com disco nectarífero. Frutos variados (lichia, guaraná, laranja, limão, manga, caju). Frutas tropicais, óleos essenciais, madeira. Frutos com cápsulas, sementes oleosas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Solanaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos"
          descrição: "Inclui plantas de folhas simples, alternas, sem estípulas, com flores hermafroditas, geralmente actinomorfas. Corola com 5 pétalas fundidas, formando tubo, funil ou campânula. Estames em número igual ao de pétalas, geralmente 5. Ovário súpero, com dois carpelos e placentação axilar. Fruto tipo baga ou cápsula, com sementes planas ou angulosas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Theaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, ervas e raramente árvores"
          descrição: "Inclui arbustos e árvores com folhas coriáceas e flores grandes. Usadas em ornamentação e produção de chá. Camellia japonica e Camellia sinensis"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ulmaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, ervas e raramente árvores"
          descrição: "Inclui árvores decíduas como os ulmeiros e zelkovas, amplamente distribuídas em regiões temperadas do Hemisfério Norte"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Urticaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos, ervas e raramente árvores"
          descrição: "Inclui diversidade morfológica de flores geralmente com cinco pétalas, folhas compostas ou simples (rosas, maçãs, morangos, figueiras, amoreiras). Frutas, ornamentais, madeira. Tricomas urticantes, folhas simples"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Velloziaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Arbustos"
          descrição: "Inclui cerca de 250 espécies distribuídas principalmente em regiões tropicais. No Brasil, abunda nos campos rupestres do Cerrado e da Cadeia do Espinhaço, com destaque para os gêneros Vellozia e Barbacenia. São plantas solitárias ou cespitosas, geralmente arbustivas, com caule de 3 cm a 6 m de altura"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Verbenaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Árvores"
          descrição: "Inclui arbustos e ervas com folhas opostas e flores pequenas. Atraem polinizadores e são usadas em paisagismo"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Vochysiaceae
        classe: Família.Botânica
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          tipo.botânico: "Árvores"
          descrição: "Inclui flores geralmente com ovário ínfero, hipanto bem desenvolvido, estames numerosos. Folhas simples e aromáticas (goiaba, eucalipto, cravo da índia), Melastomataceae, Onagraceae. Frutas tropicais, óleos essenciais, madeira. Madeira leve, flores vistosas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Abricó.de.macaco
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lecythidales"
          é.família.botânica: "Lecythidaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Couroupita guianensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "35"
          tipo.de.raiz: "Axial"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 50 anos"
          usada.para: "Ornamental e medicinal"
          descrição: "Árvore de fruto grande e lenhoso, flores com odor forte, atrai abelhas. Árvore de tronco largo e reto"
          mês.de.floração: "outubro a março"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Acácia.branca
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Acacia polyphylla"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "5"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0"
          usada.para: "Reflorestamento"
          descrição: "Árvore pouco documentada, folhas compostas e flores amarelas"
          mês.de.floração: "-"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Acácia.do.campo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Senegalia tenuifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Profunda"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Reflorestamento"
          descrição: "Árvore comum em áreas abertas e campos rupestres"
          mês.de.floração: "-"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Acácia.nativa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Senegalia sp."
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0"
          altura.máxima.da.planta: "0"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Reflorestamento"
          descrição: "Termo genérico para várias espécies nativas do gênero"
          mês.de.floração: "-"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Acácia.persa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Albizia lebbeck"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "mais de 60 anos"
          usada.para: "Ornamental e medicinal"
          descrição: "Árvore de flores perfumadas, vagens que produzem som ao vento"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Acásia.rosa
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Acacia farnesiana"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Ornamental e perfumes"
          descrição: "Flores muito perfumadas, usadas na indústria de fragrâncias"
          mês.de.floração: "-"
          bioma: "Caatinga"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Acerola
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Malpighiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Malpighia emarginata"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "3"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Frutífera"
          descrição: "Fruto rico em vitamina C, muito cultivado em quintais"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Amendoeira.de.praia
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Combretaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Terminalia catappa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "8"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 50 anos"
          usada.para: "Paisagismo urbano e sombra"
          descrição: "Árvore de folhas grandes, caducifólia, frutos comestíveis"
          mês.de.floração: "dezembro a março"
          bioma: "Litoral"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Angelim.amargoso
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Vatairea guianensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira"
          descrição: "Árvore de madeira resistente, sabor amargo nas sementes"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Angelim.pedra
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Hymenolobium petraeum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "80"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "15"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "15 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira"
          descrição: "Árvore de madeira muito resistente, usada em construção pesada"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Angelim.vermelho
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Dinizia excelsa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "8"
          diâmetro.máximo.da.copa: "15"
          altura.mínima.da.planta: "20"
          altura.máxima.da.planta: "50"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "20 anos"
          longevidade.da.planta: "mais de 200 anos"
          usada.para: "Madeira"
          descrição: "Uma das maiores árvores da Amazônia, madeira de alta densidade"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Angico.vermelho
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Anadenanthera colubrina"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "8"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "mais de 60 anos"
          usada.para: "Reflorestamento e medicinal"
          descrição: "Árvore perenifólia, com 5 a 10 m de altura, podendo atingir até 20 m de altura e 50 cm de DAP, na idade adulta. Tronco geralmente tortuoso, com acúleos dispersos e ralos. Fuste curto com até 8 m de comprimento. Ramificação: cimosa e irregular. Copa alongada, com folhagem verde-escura, e ramos com ou sem espinhos. Casca com espessura de até 15 mm. A casca externa é acinzentada, áspera e levemente fissurada. Folhas compostas, com 3 a 4 pares de pinas, folíolo mais raquis de 6 a 15 cm de comprimento, folíolo relativamente grande de 1 a 2,5 cm de comprimento por 0,5 a 1 cm de largura, com grossa glândula séssil, orbicular na base superior do pecíolo e uma menor nos extremos raquial e pinar. Pinas com ráquis pubérulo no bordo superior, com 6 a 10 pares de folíolos.  Casca rica em taninos, usada em medicina popular. Típica dos biomas Caatinga, Cerrado e Mata Atlântica (https://www.embrapa.br)"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado, Caatinga"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Araçá
        classe: Arbóreo
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Psidium cattleianum"
          tipo.botânico: "Arbóreo"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "7"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Frutífera e ornamental"
          descrição: "Arbusto ou árvore pequena com fruto pequeno e aromático, muito usado em geleias"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Araribá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Centrolobium tomentosum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 50 anos"
          usada.para: "Madeira e reflorestamento"
          descrição: "Árvore de madeira de qualidade, folhas compostas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Araucária
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Gimnosperma"
          é.classe.botânica: "Pinopsida"
          é.ordem.botânica: "Pinales"
          é.família.botânica: "Araucariaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Araucaria angustifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "15"
          altura.máxima.da.planta: "35"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "20 anos"
          longevidade.da.planta: "mais de 200 anos"
          usada.para: "Madeira e alimentação (pinhão)"
          descrição: "Árvore símbolo do sul do Brasil, pinhão comestível"
          mês.de.floração: "junho a setembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Aroeira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Anacardiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Schinus terebinthifolius"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "4"
          altura.máxima.da.planta: "12"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Medicinal e ornamental"
          descrição: "Árvore de frutos vermelhos usados como “pimenta rosa”"
          mês.de.floração: "outubro a janeiro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Barbatimão
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Stryphnodendron adstringens"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Medicinal"
          descrição: "Árvore de casca usada como cicatrizante e antisséptico"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bambu.Amarelo
        classe: Bambu
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Phylloatachya aurea"
          tipo.botânico: "Gramínea arbustiva"
          diâmetro.do.tronco: "10"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "5"
          altura.máxima.da.planta: "9"
          tipo.de.raiz: "Rizomatosa"
          profundidade.da.raiz: "0,5"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Paisagismo, artesanato, cercas vivas"
          descrição: "Bambu ornamental com colmos amarelados e entrenós curtos. Também conhecido como bambu dourado ou japonês. Muito usado em jardins e como cerca viva. Planta perene que tende a morrer após floração"
          mês.de.floração: "rara"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bambu.Gigante
        classe: Bambu
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Dendrocalumus giganteaus"
          tipo.botânico: "Gramínea arbórea"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "20"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Rizomatosa"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Paisagismo, construção civil, móveis"
          descrição: "Maior espécie de bambu do mundo. Tem colmos que podem ultrapassar 30 cm de diâmetro e 30 m de altura. Floração rara, em ciclo de 30 a 40 anos, após a qual a planta morre"
          mês.de.floração: "rara"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bambu.Imperial
        classe: Bambu
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bambusa vulgaris"
          tipo.botânico: "Gramínea arbustiva"
          diâmetro.do.tronco: "10"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Rizomatosa"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "25 anos"
          usada.para: "Paisagismo, artesanato, construção leve"
          descrição: "Bambu de colmos verdes ou amarelos com estrias. muito cultivado no Brasil para fins ornamentais e utilitários. Floresce o ano inteiro"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bambuzinho
        classe: Bambu
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bambusa gracilis"
          tipo.botânico: "Gramínea arbustiva"
          diâmetro.do.tronco: "5"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "6"
          tipo.de.raiz: "Rizomatosa"
          profundidade.da.raiz: "0,5"
          tempo.de.crescimento: "2 anos"
          longevidade.da.planta: "20 anos"
          usada.para: "Paisagismo, cercas vivas"
          descrição: "Bambu de pequeno porte, ideal para calçadas e espaços urbanos. crescimento rápido e denso. No Brasil não floresce"
          mês.de.floração: "não"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bougainville.Alice
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Caryophyllales"
          é.família.botânica: "Nyctaginaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bougainvillea spectabilis 'Alice DuPont'"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Cultivar de brácteas rosa vibrantes"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bougainville.Bárbara
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Caryophyllales"
          é.família.botânica: "Nyctaginaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bougainvillea spectabilis 'Barbara Karst'"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Cultivar de brácteas vermelhas intensas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bougainville.Napoleão
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Caryophyllales"
          é.família.botânica: "Nyctaginaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bougainvillea spectabilis 'Napoleon'"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Cultivar rara, brácteas arroxeadas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bougainville.Santa.Rita
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Caryophyllales"
          é.família.botânica: "Nyctaginaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bougainvillea spectabilis"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Brácteas coloridas, muito usada em cercas e pérgolas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bougainville.Veranera
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Caryophyllales"
          é.família.botânica: "Nyctaginaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bougainvillea glabra"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Espécie mais resistente ao calor, brácteas finas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Buriti
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Mauritia flexuosa"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Frutífera, óleos e artesanato"
          descrição: "Fruto oleoso, folhas usadas em cestaria"
          mês.de.floração: "outubro a janeiro"
          bioma: "Amazônia, Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Bursera
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Burseraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bursera simaruba"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental e medicinal"
          descrição: "Árvore de casca avermelhada com folhas compostas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Butiá
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Butia capitata"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "4"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "80 anos"
          usada.para: "Frutífera e paisagismo"
          descrição: "Fruto ácido, usado em doces e licores"
          mês.de.floração: "setembro a dezembro"
          bioma: "Pampa"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cabreúva
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Myroxylon peruiferum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de casca que fornece bálsamo aromático, usado como expectorante"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cabreúva.vermelha
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Myroxylon balsamum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de casca que fornece bálsamo aromático, usado como expectorante"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cacto.Mandacaru
        classe: Cacto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Caryophyllales"
          é.família.botânica: "Cactaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cereus jamacaru"
          tipo.botânico: "Cacto"
          diâmetro.do.tronco: "0,5"
          diâmetro.mínimo.da.copa: "1"
          diâmetro.máximo.da.copa: "3"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante e superficial"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "100 anos"
          usada.para: "Paisagismo urbano, alimentação e forragem"
          descrição: "Caule colunar, espinhoso, armazena água. flores noturnas grandes e vistosas"
          mês.de.floração: "outubro a janeiro"
          bioma: "Caatinga"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cagaita
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Eugenia dysenterica"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "8"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,2"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera e medicinal"
          descrição: "Árvore de fruto amarelo, laxante natural"
          mês.de.floração: "outubro a dezembro"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cajá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Anacardiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Spondias mombin"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "8"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Árvore também conhecida como Taperebá, tem fruto ácido, muito usado em sucos"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cajarana.doce
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Anacardiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Spondias dulcis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "8"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Árvore de fruto doce, muito usado em compotas"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Camboatá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Sapindaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cupania vernalis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "5"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Reflorestamento"
          descrição: "Árvore de folhas compostas, fruto comestível"
          mês.de.floração: "-"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cambuci
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Campomanesia phaea"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "8"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera e ornamental"
          descrição: "Árvore com fruto ácido, usado em doces e licores"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canafístula
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Peltophorum dubium"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 50 anos"
          usada.para: "Paisagismo urbano e madeira"
          descrição: "Árvore de flores amarelas em cachos, madeira resistente"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica, Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.amarela
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Nectandra megapotamica"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de madeira aromática, folhas usadas em chás"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.coroada
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ocotea puberula"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de folhas com bordas onduladas, madeira leve"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.de.ema
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Pandanales"
          é.família.botânica: "Velloziaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Vellozia spp."
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "3"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental e medicinal"
          descrição: "Folhas rígidas, resistente à seca"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.de.velho
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Melastomataceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Miconia albicans"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Medicinal"
          descrição: "Usada em chás para dores articulares"
          mês.de.floração: "setembro a novembro"
          bioma: "Caatinga"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.guaicá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ocotea guianensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de madeira aromática, usada em construção"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.preta
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ocotea catharinensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de madeira aromática, usada em móveis e construção"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Canela.sassafrás
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ocotea odorifera"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e óleos essenciais"
          descrição: "Árvore de madeira leve, fonte de óleo aromático"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Carnaúba
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Copernicia prunifera"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Artesanato e ceras"
          descrição: "Fonte da cera de carnaúba, muito usada na indústria"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Caatinga"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Caroba
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Jacaranda caroba"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Medicinal"
          descrição: "Árvore usada em medicina popular, folhas compostas"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cássia.imperial
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cassia fistula"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental"
          descrição: "Flores amarelas em cachos pendentes"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Castanheira.do.pará
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lecythidales"
          é.família.botânica: "Lecythidaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bertholletia excelsa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "10"
          diâmetro.máximo.da.copa: "20"
          altura.mínima.da.planta: "25"
          altura.máxima.da.planta: "50"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "15 anos"
          longevidade.da.planta: "mais de 200 anos"
          usada.para: "Madeira e alimentação"
          descrição: "Produz a castanha-do-pará, uma das maiores árvores da floresta"
          mês.de.floração: "outubro a janeiro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cedro.rosa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Meliaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cedrela fissilis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e reflorestamento"
          descrição: "Madeira leve e aromática, usada em móveis"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Cinamomo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Meliaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Melia azedarach"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental e sombra"
          descrição: "Frutos tóxicos, folhas compostas, muito usada em calçadas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Copaíba
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Copaifera langsdorffii"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Medicinal e reflorestamento"
          descrição: "Óleo-resina com propriedades anti-inflamatórias"
          mês.de.floração: "outubro a dezembro"
          bioma: "Cerrado, Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Coqueiro.jerivá
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Syagrus romanzoffiana"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental e frutífera"
          descrição: "Fruto comestível, muito usada em paisagismo"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Dama.da.Noite
        classe: Arbóreo
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Solanales"
          é.família.botânica: "Solanaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cestrum nocturnum"
          tipo.botânico: "Arbóreo"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "2 anos"
          longevidade.da.planta: "perenne"
          usada.para: "Medicinal e ornamental"
          descrição: "Arbusto ou árvore pequena de flores pequenas, brancas, tubulares, com perfume intenso que se intensifica à noite. Conhecida também como 'Jasmim da noite', tem floração noturna atrai mariposas. É de crescimento rápido, muito usada em cercas e muros"
          mês.de.floração: "setembro, outubro, novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Embaúba
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Urticaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cecropia pachystachya"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Reflorestamento e fauna"
          descrição: "Tronco oco, abriga formigas, folhas grandes e palmatilobadas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Erva.mate
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Aquifoliales"
          é.família.botânica: "Aquifoliaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ilex paraguariensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Medicial e alimentação"
          descrição: "Folhas usadas para chimarrão e tereré"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Espinheira.santa
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Celastrales"
          é.família.botânica: "Celastraceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Maytenus ilicifolia"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "mais de 30 anos"
          usada.para: "Medicinal (gastrointestinal)"
          descrição: "Folhas com bordas espinhosas, usada em chás"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Eucalipto
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Eucalyptus spp."
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "6 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Madeira, papel e óleos"
          descrição: "Crescimento rápido, folhas aromáticas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica (cultivo)"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Eucalipto.Rosa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Eucalyptus grandis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "30"
          altura.máxima.da.planta: "55"
          tipo.de.raiz: "Pivotante Axial"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "6 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Madeira serrada, celulose e carvão vegetal"
          descrição: "Árvore de tronco retilíneo, casca lisa que se desprende em placas. Crescimento rápido, de madeira clara e homogênea"
          mês.de.floração: "agosto a outubro"
          bioma: "Mata Atlântica (cultivo)"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Eucalipto.Urofila
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Eucalyptus urophylla"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "20"
          altura.máxima.da.planta: "35"
          tipo.de.raiz: "Pivotante Axial"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "6 anos"
          longevidade.da.planta: "35 anos"
          usada.para: "Madeira para construção e energia"
          descrição: "Árvore de casca rugosa e fibrosa, com boa adaptação a solos pobres e ácidos. Madeira de densidade média"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado e Mata Atlântica (cultivo)"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Falsa.seringueira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Euphorbiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Sapium glandulosum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0"
          altura.máxima.da.planta: "0"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Reflorestamento"
          descrição: "Sdado"
          mês.de.floração: "-"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Fedegoso
        classe: Arbóreo
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Senna macranthera"
          tipo.botânico: "Arbóreo"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "8"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Medicinal e ornamental"
          descrição: "Arbusto ou árvore pequena de tronco fino e ramificado. É uma planta medicinal brasileira de crescimento rápido, muito usada na medicina popular por suas propriedades laxantes, anti-inflamatórias e antioxidantes. Também conhecida como Manduirana, tem flores amarelas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Fícus.Benjamin
        classe: Arbóreo
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus benjamina"
          tipo.botânico: "Arbóreo"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental e sombra"
          descrição: "Arbusto ou árvore pequena ornamental com raízes aéreas agressivas. até 30 m de altura em ambiente natural. Folhas pequenas, elípticas, brilhantes, verde ou variegadas. Frutos pequenos e vermelhos que atraem pássaros. Usadas em decoração de interiores, bonsai e paisagismo, mas não recomendada para calçadas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus carica"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera"
          descrição: "Fruto doce e carnoso, muito cultivado em regiões temperadas. Conhecida também como Figueira da Europa"
          mês.de.floração: "junho a setembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus spp."
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Paisagismo urbano e sombra"
          descrição: "Raízes aéreas, folhas grandes, frutos comestíveis. Frequentemente cobertas por lianas como cipós"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira.branca
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus adhatodifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Sombra e fauna"
          descrição: "Fruto comestível, folhas claras"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira.brava
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus maxima"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Sombra e fauna"
          descrição: "Usada em praças e parques, mas não recomendada para calçadas estreitas devido ao porte e raízes agressivas. Seus frutos atraem diversas espécies, pode contribuir para a biodiversidade e o reflorestamento. Galhos quase sempre horizontais e tronco retorcido"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira.da.caatinga
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus cestrifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0"
          altura.máxima.da.planta: "0"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Sombra e fauna"
          descrição: "Possui raízes profundas que ajudam a captar água subterrânea, essencial para sobreviver às longas estiagens. Folhagem caducifólia, perde as folhas durante a seca para reduzir a perda de água por transpiração. Frutos comestíveis para aves e mamíferos. Atua como fonte de sombra e abrigo para diversas espécies da fauna da Caatinga, além de ajudar na manutenção do solo"
          mês.de.floração: "-"
          bioma: "Caatinga"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira.das.pedras
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus clusiifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0"
          altura.máxima.da.planta: "0"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Sombra e fauna"
          descrição: "Árvore nativa do Brasil, ocorrendo em diversos biomas como a Mata Atlântica, Cerrado, Amazônia e Pantanal. Ela é notável por seu comportamento hemiepífito, muitas vezes germina sobre outras árvores ou estruturas como muros e pedras, desenvolvendo raízes que crescem até o solo e podem envolver ou até sufocar o hospedeiro. Pode atingir até 18 metros, com copa frondosa e densa, tronco curto e raízes aéreas. Folhas verdes, ovais a elípticas, coriáceas e brilhantes. Frutos: Figos vermelhos, globosos, muito apreciados por aves. Hemiepífita estranguladora, cresce sobre outra planta ou estrutura e, ao alcançar o solo, suas raízes se expandem e podem sufocar o hospedeiro"
          mês.de.floração: "-"
          bioma: "Amazônia, Cerrado, Mata Atlântica e Pantanal"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira.lira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus lyrata"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Árvore tropical perenifólia com até 15 m em ambiente natural. Folhas grandes, coriáceas, com formato de instrumento musical (lira). Frutos pequenos figos esverdeados, raramente férteis fora do habitat. Usada em decoração de interiores, absorção de poluição sonora, paisagismo em vasos ou parques"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Figueira.mata.pau
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ficus gomelleira"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Superficial"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Sombra e fauna"
          descrição: "Árvore nativa do Brasil de grande porte (até 30 m), com raízes aéreas que estrangulam outras árvores, daí o nome 'mata-pau'. Folhas grandes, ovais, com nervuras marcadas. produzem látex branco"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Flamboyant
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Delonix regia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "8"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental"
          descrição: "Flores vermelhas intensas, copa ampla"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Freixo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Oleaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Fraxinus uhdei"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e paisagismo"
          descrição: "Árvore perene de madeira clara e resistente, com folhas compostas e copa arredondada. Flores unissexuais agrupadas em panículas, frutos alados (samaras). Valorizado por sua beleza, resistência ao vento e madeira de alta qualidade. No entanto, seu porte e sistema radicular exigem espaço amplo, sendo mais adequado para parques, avenidas largas e áreas verdes urbanas planejadas"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Fruta.pão
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Artocarpus altilis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Alimentação, sombra"
          descrição: "Originário de Madagascar, mas amplamente cultivado no Brasil. Muito usado em paisagismo urbano por sua florada vermelha intensa. Apesar de sua beleza, não é recomendada para calçadas devido ao porte e raízes agressivas. Raízes são rasas e agressivas, podendo levantar calçadas e estruturas próximas"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grumixama
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Eugenia brasiliensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera e ornamental"
          descrição: "Árvore nativa da Mata Atlântica brasileira, com grande valor ornamental e frutífero. Ela pode ser usada em calçadas e jardins, desde que haja espaço adequado para sua copa"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Guapuruvu
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Schizolobium parahyba"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "8"
          diâmetro.máximo.da.copa: "15"
          altura.mínima.da.planta: "15"
          altura.máxima.da.planta: "35"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "mais de 50 anos"
          usada.para: "Reflorestamento e madeira leve"
          descrição: "Crescimento rápido, tronco oco, folhas compostas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Guaricica
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Vochysiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Vochysia divergens"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Reflorestamento e madeira"
          descrição: "Importante para áreas alagadas, madeira leve"
          mês.de.floração: "setembro a novembro"
          bioma: "Pantanal"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Imbuia
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ocotea porosa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira nobre"
          descrição: "Madeira escura e resistente, muito valorizada"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ingá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Inga edulis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e sombra"
          descrição: "Fruto com polpa branca adocicada, atrai fauna"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Amazônia, Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ipê.amarelo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Handroanthus albus"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "mais de 60 anos"
          usada.para: "Ornamental e madeira"
          descrição: "Árvore de floração intensa amarela, muito usada em paisagismo urbano. É um símbolo nacional em Brasil. Também conhecido como lapacho em Argentina"
          mês.de.floração: "agosto a setembro"
          bioma: "Cerrado, Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ipê.branco
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Handroanthus roseo-albus"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "mais de 60 anos"
          usada.para: "Ornamental"
          descrição: "Árvore de floração branca, muito ornamental, comum em arborização urbana. Também conhecido como lapacho em Argentina"
          mês.de.floração: "agosto a setembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ipê.mirim
        classe: Arbóreo
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Tecoma stans"
          tipo.botânico: "Arbóreo"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "6"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental e medicinal"
          descrição: "Arbusto ou árvore pequena de floração amarela. Conhecida como: Ipê-de-jardim, Bignonia-amarela, Guarã-guarã, Ipezinho-de-jardim. Usada como arborização urbana. Dispersa fácil e a sombra da sua densa copa pode sufocar plantas rasteiras ao seu redor.  Também conhecido como lapacho em Argentina"
          mês.de.floração: "abril a julho"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Ipê.roxo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Handroanthus impetiginosus"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "mais de 60 anos"
          usada.para: "Ornamental e madeira"
          descrição: "Árvore de flores roxas vibrantes, muito usada em paisagismo. Conhecida também como Pau d' arco roxo, é muito ornamental. Sua madeira possui alta resistência e bastante valorizada no mercado externo, utilizada em obras, construção pesada, quilhas de navios, instrumentos musicais e vastamente utilizada para fabricação de pisos. Desbastes seletivos ocorrem entre 4 e 8 anos de idade para a produção e madeira. É resistente às geadas. (https://www.ibflorestas.org.br). Também conhecido como lapacho em Argentina"
          mês.de.floração: "agosto a setembro"
          bioma: "Cerrado, Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jabuticabeira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Plinia cauliflora"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera"
          descrição: "Frutos nascem diretamente no tronco, sabor doce"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jacarandá.caviúna
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Dalbergia miscolobium"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira nobre"
          descrição: "Árvore de madeira escura e resistente, muito valorizada"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jacarandá.da.bahia
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Dalbergia nigra"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira nobre"
          descrição: "Árvore de madeira escura e valiosa, protegida por lei. Também conhecida como Caviúna"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jacarandá.de.copaia
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Jacaranda copaia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e reflorestamento"
          descrição: "Árvore de madeira leve e folhas compostas"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jacarandá.de.minas
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Machaerium villosum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e reflorestamento"
          descrição: "Árvore conhecida como Jacarandá paulista ou caroba, tem madeira escura e folhas compostas. Utilizada para reflorestamento e arborização urbana. De crescimento rápido, natural de Minas Gerais até Rio Grande do Sul. Pouco agressiva, de porte médio e extremamente ornamental pela sua floração rósea. Indicada para calçadas sem fiação elétrica. Planta decídua, heliófita, pioneira (capaz de recuperação ecológica de áreas degradadas). É característica de encostas rochosas da floresta latifoliada e transição para o cerrado (https://www.ibflorestas.org.br)"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jacarandá.mimoso
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Jacaranda mimosifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental"
          descrição: "Árvore de até 15 m de altura, com casca fina e acinzentada. Folhas opostas, compostas bipinada, de 10 a 25 cm de comprimento com folíolos pequenos, glabros e de bordo serreado. Flores com coloração azulado-lilás, arranjadas em inflorescências piramidais densas. Os frutos são cápsulas lenhosas, muito duras e contendo numerosas sementes aladas. É uma espécie pioneira, ou seja, é capaz de colonizar ambientes inóspitos e iniciar a recuperação ecológica de áreas degradadas (https://www.ibflorestas.org.br)"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jambo.vermelho
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Syzygium malaccense"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e ornamental"
          descrição: "Árvore de fruto vermelho brilhante, sabor suave"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jamelão
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Syzygium cumini"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e medicinal"
          descrição: "Fruto roxo escuro, usado em sucos e doces"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jatobá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Hymenaea courbaril"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "15 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Frutífera e madeira"
          descrição: "Fruto farináceo, madeira de alta densidade. Suas copas amplas favorecem o crescimento de lianas"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia, Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jatobá.do.cerrado
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Hymenaea stigonocarpa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Frutífera e madeira"
          descrição: "Fruto farináceo, madeira de alta densidade"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jequitibá.branco
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lecythidales"
          é.família.botânica: "Lecythidaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cariniana estrellensis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "8"
          diâmetro.máximo.da.copa: "15"
          altura.mínima.da.planta: "20"
          altura.máxima.da.planta: "40"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "20 anos"
          longevidade.da.planta: "mais de 200 anos"
          usada.para: "Madeira e conservação"
          descrição: "Uma das maiores árvores do Brasil, tronco monumental, claro e reto. Em língua tupi, significa 'gigante da floresta' ou 'patriarca da floresta'. Seu tronco serve de suporte para diversas lianas"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jequitibá.rosa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lecythidales"
          é.família.botânica: "Lecythidaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cariniana legalis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "200"
          diâmetro.mínimo.da.copa: "10"
          diâmetro.máximo.da.copa: "20"
          altura.mínima.da.planta: "20"
          altura.máxima.da.planta: "50"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "3"
          tempo.de.crescimento: "20 anos"
          longevidade.da.planta: "mais de 500 anos"
          usada.para: "Madeira e conservação"
          descrição: "Uma das maiores árvores do Brasil, tronco monumental. Apresenta tom avermelhado na primavera e suas flores são claras ou vermelhas. Em língua tupi, significa 'gigante da floresta' ou 'patriarca da floresta'. Seu tronco serve de suporte para diversas lianas"
          mês.de.floração: "outubro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jequitibá.vermelho
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Ericales"
          é.família.botânica: "Lecythidaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cariniana rubra"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "80"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "18"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira, paisagismo e reflorestamento"
          descrição: "Uma das maiores árvores do Brasil, tronco monumental. Apresenta tom avermelhado na primavera e suas flores vermelhas em racemos, fruto pixídio, sementes apreciadas por fauna. Em língua tupi, significa 'gigante da floresta' ou 'patriarca da floresta' Seu tronco serve de suporte para diversas lianas"
          mês.de.floração: "agosto a setembro"
          bioma: "Mata de galeria e várzeas inundáveis"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Jucá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Libidibia ferrea"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Casca rica em taninos, usada como anti-inflamatório"
          mês.de.floração: "setembro a novembro"
          bioma: "Caatinga"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Magnólia
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Magnoliales"
          é.família.botânica: "Magnoliaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Magnolia grandiflora"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental"
          descrição: "Flores grandes e perfumadas, folhas brilhantes"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Manacá.da.serra
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Melastomataceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Tibouchina mutabilis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental"
          descrição: "Flores mudam de cor com o tempo: branco, rosa, roxo"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Manacá.da.serra.anã
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Melastomataceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Tibouchina mutabilis 'Compacta'"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "1,5"
          altura.máxima.da.planta: "3"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Versão compacta do manacá, ideal para calçadas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Maracujazeiro.do.mato
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Passifloraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Passiflora cincinnata"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Frutífera e medicinal"
          descrição: "Fruto aromático, resistente à seca"
          mês.de.floração: "setembro a novembro"
          bioma: "Caatinga"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Mogno
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Meliaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Swietenia macrophylla"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "15"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "15 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira nobre"
          descrição: "Madeira valiosa, protegida por lei"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Mulungu
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Erythrina verna"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Medicinal e ornamental"
          descrição: "Flores vermelhas, usada como calmante natural"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Murici
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Malpighiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Byrsonima crassifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera"
          descrição: "Fruto pequeno e ácido, muito usado em doces"
          mês.de.floração: "outubro a dezembro"
          bioma: "Cerrado"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Murta
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Rutaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Murraya paniculata"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "20"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental e cercas vivas"
          descrição: "Flores perfumadas, muito usada em jardins e calçadas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Mutamba
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malvales"
          é.família.botânica: "Malvaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Guazuma ulmifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Medicinal e sombra"
          descrição: "Folhas e casca usadas em chás medicinais"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Neve.da.montanha
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Euphorbiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Euphorbia leucocephala"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Flores brancas abundantes, parece coberta de neve"
          mês.de.floração: "dezembro a janeiro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Oiti
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Chrysobalanaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Moquilea tomentosa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Paisagismo urbano"
          descrição: "Árvore de folhas densas, também conhecida como 'Licania tomentosa'. Oiti, em tupi, significa 'massa comprimida'. É uma das melhores opções para calçadas urbanas. Raízes não invasivas e boa adaptação ao clima tropical. Atrai pouca fauna urbana contribuindo com a limpeça. A casca tem pigmentação acinzentada. O caule é proporcionalmente curto com relação ao tamanho da copa"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Oiticica
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Chrysobalanaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Licania rigida"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Óleo vegetal e reflorestamento"
          descrição: "Árvore utilizada para produzir óleos para tintas e sabões. Daí o seu nome Oiticica, que em tupi significa 'resinoso'"
          mês.de.floração: "setembro a novembro"
          bioma: "Caatinga"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Olmo.Vermelho
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Ulmaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ulmus rubra"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Medicinal e ornamental"
          descrição: "Casca usada em medicina natural, folhas serrilhadas"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Paineira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malvales"
          é.família.botânica: "Malvaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ceiba speciosa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Ornamental e sombra"
          descrição: "Tronco espinhoso, flores rosa grandes"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.azul
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bismarckia nobilis"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "4"
          altura.máxima.da.planta: "12"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental"
          descrição: "Folhas azuladas, muito usada em paisagismo tropical"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.de.leque
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Licuala grandis"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Folhas em forma de leque, muito decorativa"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.imperial
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Roystonea oleracea"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "15"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Ornamental"
          descrição: "Palmeira nativa das Antilhas. De porte imponente, tem valor simbólico. Pode atingir até 40 metros de altura, com tronco liso e colunar de cor esbranquiçada, mais largo em sua base. Entre o termino do tronco e a parte onde nascem as folhas, há uma seção verde, mais grossa.. Muito usada em paisagismo de grandes áreas, como praças e entradas monumentais. Não é recomendada para calçadas estreitas devido ao porte e queda de frutos. Se atribui a Dom João VI a plantação da primeira palmeira (Palma Mater) desta espécie no Jardim Botánico de Rio de Janeiro em 1809. O seu nome científico faz referência ao general americano Roy Stone (1836-1905). A rua Paysandú, de Rio de Janeiro, tem uma alameda monumental de palmeiras imperiais plantadas em 1865 por ordem de Pedro II (https://museunacional.ufrj.br/hortobotanico)"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.pata.de.elefante
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Asparagales"
          é.família.botânica: "Asparagaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Beaucarnea recurvata"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Ornamental"
          descrição: "Base engrossada, folhas finas e arqueadas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.rabo.de.peixe
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Caryota urens"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental"
          descrição: "Folhas bipartidas lembram cauda de peixe"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.real
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Archontophoenix cunninghamiana"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Ornamental"
          descrição: "Tronco esguio, folhas arqueadas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Palmeira.talipot
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Corypha umbraculifera"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "130"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "5"
          altura.mínima.da.planta: "20"
          altura.máxima.da.planta: "30"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1 até 3 m"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "80 anos"
          usada.para: "Ornamental em parques urbanos"
          descrição: "Tronco esguio com folhas palmadas em leque, com até 5 m de envergadura. Também é chamada de palmeira-parasol ou palma de Ceilão. Após floração deve ser monitorada por especialistas, pois pode apresentar risco de queda"
          mês.de.floração: "Monocárpica, floresce uma única vez após 60 a 80. Após a floração, entra em senescência e as folhas secam o tronco perde vigor e a planta morre. Nessa época, produz milhões de frutos esféricos. O evento pode ser apreciado no aterro do Flamengo em Novembro de 2025, pois as palmeiras plantadas há mais de 60 anos pelo paisagista Roberto Burle Marx finalmente revelaram o seu espetáculo mais grandioso"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pata.de.vaca
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bauhinia forficata"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Medicinal e ornamental"
          descrição: "Folhas bilobadas, usada para diabetes"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.Brasil
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Paubrasilia echinata"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 100 anos"
          usada.para: "Madeira e corantes"
          descrição: "Árvore de madeira nobre e flores vermelhas. É símbolo nacional do Brasil. Presente em projetos paisagísticos"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.cigarra
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Platypodium elegans"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Reflorestamento"
          descrição: "Folhas compostas, vagens grandes"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.cravo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Dicypellium caryophyllaceum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de frutos aromáticos que pode atingir até 20 metros de altura. Conhecida também como cravo do maranhão, imira ataia e licari cani"
          mês.de.floração: "-"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.dalho
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Brassicales"
          é.família.botânica: "Phytolaccaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Gallesia integrifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Medicinal e ornamental"
          descrição: "Odor forte, folhas compostas"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.darco
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Bignoniaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Handroanthus spp."
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "8 anos"
          longevidade.da.planta: "mais de 60 anos"
          usada.para: "Ornamental e madeira"
          descrição: "Árvores tropicais amplamente conhecidos no Brasil como os ipês, famosos por suas flores exuberantes e madeira resistente"
          mês.de.floração: "agosto a setembro"
          bioma: "Cerrado, Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.abacate
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Persea americana"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto rico em gordura saudável, folhas aromáticas"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.açaí
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Euterpe oleracea"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e palhas"
          descrição: "Fruto roxo escuro, muito usado em alimentação e bebidas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.bacaba
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Oenocarpus bacaba"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto roxo escuro, usado em bebidas regionais"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.bacuri
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Clusiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Platonia insignis"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto grande e aromático, muito usado em doces"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.balsa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malvales"
          é.família.botânica: "Malvaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ochroma pyramidale"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Madeira leve"
          descrição: "Madeira extremamente leve, usada em aeromodelismo"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.bugre
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Boraginales"
          é.família.botânica: "Boraginaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cordia salicifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Medicinal"
          descrição: "Usado em chás para emagrecimento e diurético"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.cacau
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malvales"
          é.família.botânica: "Malvaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Theobroma cacao"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "4"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Alimentação"
          descrição: "Produz o fruto do qual se extrai o chocolate"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.café
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Gentianales"
          é.família.botânica: "Rubiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Coffea arabica"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "4"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "30 anos"
          usada.para: "Alimentação"
          descrição: "Produz os grãos de café, muito cultivado no Brasil"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.candeia
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Asterales"
          é.família.botânica: "Asteraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Gochnatia polymorpha"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0"
          altura.máxima.da.planta: "0"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "0 anos"
          longevidade.da.planta: "0 anos"
          usada.para: "Madeira e óleos essenciais"
          descrição: "Fonte de óleo essencial usado em cosméticos e medicamentos"
          mês.de.floração: "-"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.cupuaçu
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malvales"
          é.família.botânica: "Malvaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Theobroma grandiflorum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto aromático, muito usado em doces e cosméticos"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.goiaba
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Psidium guajava"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera"
          descrição: "Fruto muito consumido, folhas usadas em chás"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.jaca
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Rosales"
          é.família.botânica: "Moraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Artocarpus heterophyllus"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto grande e aromático, rico em fibras"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.jenipapo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Gentianales"
          é.família.botânica: "Rubiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Genipa americana"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e corantes"
          descrição: "Fruto usado em doces e bebidas, casca corante"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.manga
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Anacardiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Mangifera indica"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto tropical muito consumido, folhas grandes"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.maracujá
        classe: Trepadeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Passifloraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Passiflora edulis"
          tipo.botânico: "Trepadeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "1 anos"
          longevidade.da.planta: "10 anos"
          usada.para: "Frutífera e medicinal"
          descrição: "Fruto aromático, usado em sucos e calmantes"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.pitomba
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Sapindaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Talisia esculenta"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto pequeno e doce, muito usado em quintais"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.pupunha
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bactris gasipaes"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e palmitos"
          descrição: "Fruto comestível, fonte de palmito sustentável"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.sabão
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Sapindaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Sapindus saponaria"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Reflorestamento e sabão natural"
          descrição: "Fruto contém saponina, usado como detergente natural"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.tamarindo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Tamarindus indica"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e medicinal"
          descrição: "Fruto ácido, usado em culinária e medicina popular"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.de.tucum
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Astrocaryum vulgare"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Artesanato e óleos"
          descrição: "Fibra usada em cordas, fruto oleoso"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.ferro
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Caesalpinia ferrea"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e ornamental"
          descrição: "Madeira densa e escura, muito resistente"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.marfim
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Rutaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Balfourodendron riedelianum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira nobre"
          descrição: "Madeira clara e uniforme, muito valorizada"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.mulato
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Gentianales"
          é.família.botânica: "Rubiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Calycophyllum spruceanum"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Casca lisa e brilhante, usada em medicina popular"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.rosa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Laurales"
          é.família.botânica: "Lauraceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Aniba rosaeodora"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e óleos essenciais"
          descrição: "Fonte de óleo de pau-rosa, usado em perfumaria"
          mês.de.floração: "setembro a novembro"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pau.santo
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Burseraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bursera graveolens"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Aromático, espiritual"
          descrição: "Madeira aromática usada em defumações"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Paxiúba
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Socratea exorrhiza"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "20"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "5"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Aerea adventícia"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "-"
          longevidade.da.planta: "-"
          usada.para: "Usada em ripas para construções rústicas"
          descrição: "Palmeira de raizes aereas adventícias convergentes formando um cone destacado, de hasta 2 m, de cujo vértice inicia a estirpe solitária. Conhecida também como 'Palmeira andante', pela característica morfológica de suas raizes"
          mês.de.floração: "-"
          bioma: "Amazônia"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pequi
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Caryocaraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Caryocar brasiliense"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e óleos"
          descrição: "Fruto oleoso e aromático, muito usado na culinária regional"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Peroba.rosa
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Gentianales"
          é.família.botânica: "Apocynaceae"
          é.código.de.conservação: "Em.Perigo"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Aspidosperma polyneuron"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira nobre"
          descrição: "Madeira rosada, muito usada em construção"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pitangueira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Myrtaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Eugenia uniflora"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera e ornamental"
          descrição: "Árvore de fruto vermelho ou roxo, sabor ácido e doce"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Plátano
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Proteales"
          é.família.botânica: "Platanaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Platanus acerifolia"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "6"
          diâmetro.máximo.da.copa: "12"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Ornamental e sombra"
          descrição: "Árvore de folhas grandes e lobadas, muito usada em arborização urbana. Frondosa, com tronco descamante e folhas lobadas. muito ornamental. Resistente à poluição, ao vento e à compactação do solo, o que o torna uma excelente escolha para ambientes urbanos, no entanto, suas folhas e sementes podem causar alergias respiratórias em algumas pessoas. Sua copa ampla exige espaço aéreo. É ideal para formar alamedas e proporcionar sombra em áreas públicas"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Quaresmeira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Melastomataceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Tibouchina granulosa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental"
          descrição: "Árvore de flores roxas intensas, símbolo da Quaresma"
          mês.de.floração: "março a maio"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Resedá
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Lythraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Lagerstroemia indica"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Ornamental"
          descrição: "Árvore de flores em tonalidade rosa que crescem em cachos. Muito usada em calçadas estreitas, não interfere na rede aérea. Tolerante à poda e a clima seco, tem porte controlado e ornamental. Tronco de casca lisa cores marrom claro ou cinza. Pode ser propagar por estáquia dos seus galhos"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Romã
        classe: Arbusto
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Myrtales"
          é.família.botânica: "Lythraceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Punica granatum"
          tipo.botânico: "Arbusto"
          diâmetro.do.tronco: "30"
          diâmetro.mínimo.da.copa: "3"
          diâmetro.máximo.da.copa: "6"
          altura.mínima.da.planta: "3"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "3 anos"
          longevidade.da.planta: "40 anos"
          usada.para: "Frutífera e ornamental"
          descrição: "Fruto vermelho com sementes suculentas, usado em sucos e doces"
          mês.de.floração: "setembro a novembro"
          bioma: "Cultivada"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Salgueiro.Branco
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Euphorbiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Salix alba"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "100"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Axial"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "5 a 10 anos"
          longevidade.da.planta: "40 a 100 anos"
          usada.para: "Medicinal fitoterápico (fonte de salicina, precursor da aspirina), ornamentação, estabilização de solos"
          descrição: "Árvore de folhas lanceoladas, casca cinzenta, ramos flexíveis. Proporciona elementos para uso medicinal para dor e febre. Em Argentina é da famílina de árvores conhecidas como 'sauces'"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Salgueiro.Vimeiro
        classe: Arbóreo
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Euphorbiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Salix viminalis"
          tipo.botânico: "Arbóreo"
          diâmetro.do.tronco: "0"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "7"
          altura.máxima.da.planta: "10"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "5 anos"
          longevidade.da.planta: "50 anos"
          usada.para: "Biomassa, cestaria, restauração ambiental e fixação de margens de rios"
          descrição: "Arbusto ou árvore pequena, geralmente entre 3 e 7 metros de altura. Pode atingir até 10 metros em condições ideais. Folhas: Longas, estreitas e lanceoladas, com margens finamente serrilhadas. Superfície superior verde-escura e inferior esbranquiçada. Ramos muito finos, flexíveis e longos, ideais para trançados e cestaria. Flores pequenas, dispostas em amentilhos (inflorescências alongadas), com floração no início da primavera. Planta dióica (flores masculinas e femininas em indivíduos diferentes). Sistema radicular denso e superficial, com boa capacidade de fixação em solos úmidos. Em Argentina é da famílina de árvores conhecidas como 'sauces'"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sangra.de.água
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Malpighiales"
          é.família.botânica: "Euphorbiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Croton urucurana"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "-"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Medicinal e reflorestamento"
          descrição: "Árvore de rápido crescimento, com raízes superficiais adaptadas a ambientes úmidos. Seu uso medicinal é amplamente difundido, e sua presença é valiosa para apicultura e recuperação ecológica. A casca libera seiva avermelhada"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sibipiruna
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Caesalpinia pluviosa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "50"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Ornamental e sombra"
          descrição: "Árvore de flores amarelas, muito usada em arborização urbana"
          mês.de.floração: "setembro a novembro"
          bioma: "Mata Atlântica"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sucupira
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Bowdichia virgilioides"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "60"
          diâmetro.mínimo.da.copa: "5"
          diâmetro.máximo.da.copa: "10"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "25"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "1,5"
          tempo.de.crescimento: "10 anos"
          longevidade.da.planta: "mais de 80 anos"
          usada.para: "Madeira e medicinal"
          descrição: "Árvore de sementes usadas em chás anti-inflamatórios, madeira resistente"
          mês.de.floração: "setembro a novembro"
          bioma: "Cerrado"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Tamareira
        classe: Palmeira
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Arecales"
          é.família.botânica: "Arecaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Phoenix dactylifera"
          tipo.botânico: "Palmeira"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "10"
          altura.máxima.da.planta: "20"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera"
          descrição: "Fruto doce e energético, muito cultivado em regiões áridas"
          mês.de.floração: "janeiro a dezembro"
          bioma: "Cultivada"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Umbuzeiro
        classe: Árvore
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Sapindales"
          é.família.botânica: "Anacardiaceae"
          é.código.de.conservação: "Pouco.Preocupante"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Spondias tuberosa"
          tipo.botânico: "Árvore"
          diâmetro.do.tronco: "40"
          diâmetro.mínimo.da.copa: "4"
          diâmetro.máximo.da.copa: "8"
          altura.mínima.da.planta: "6"
          altura.máxima.da.planta: "15"
          tipo.de.raiz: "Pivotante"
          profundidade.da.raiz: "2"
          tempo.de.crescimento: "7 anos"
          longevidade.da.planta: "60 anos"
          usada.para: "Frutífera e medicinal"
          descrição: "Árvore de fruto suculento, importante na alimentação do semiárido"
          mês.de.floração: "dezembro a fevereiro"
          bioma: "Caatinga"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Helicônia
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Zingiberales"
          é.família.botânica: "Heliconiaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Heliconia rostrata"
          tipo.botânico: "Herbácea"
          diâmetro.mínimo.da.copa: "1"
          diâmetro.máximo.da.copa: "2"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "2"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0,5"
          tempo.de.crescimento: "2 anos"
          usada.para: "Ornamentação urbana e jardins"
          descrição: "Usadas em Jardins tropicais"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Caliandra
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Calliandra brevipes"
          tipo.botânico: "Arbusto"
          diâmetro.mínimo.da.copa: "1"
          diâmetro.máximo.da.copa: "3"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "3"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "5 anos"
          usada.para: "Ornamentação urbana e cercas vivas"
          descrição: "Usadas em  Cercas vivas"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Begônia
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Cucurbitales"
          é.família.botânica: "Begoniaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Begonia cucullata"
          tipo.botânico: "Herbácea"
          diâmetro.mínimo.da.copa: "0.3"
          diâmetro.máximo.da.copa: "0.5"
          altura.mínima.da.planta: "0.2"
          altura.máxima.da.planta: "0.4"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "0,3"
          tempo.de.crescimento: "1 anos"
          usada.para: "Usada em vasos"
          descrição: "Usadas em Vasos"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Dipladênia
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Gentianales"
          é.família.botânica: "Apocynaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Mandevilla sanderi"
          tipo.botânico: "Trepadeira"
          diâmetro.mínimo.da.copa: "1"
          diâmetro.máximo.da.copa: "2"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "4"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "4 anos"
          usada.para: "Usada em pergolados"
          descrição: "Usadas em Pérgolas"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Epidendrum
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Asparagales"
          é.família.botânica: "Orchidaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Epidendrum secundum"
          tipo.botânico: "Epífita"
          diâmetro.mínimo.da.copa: "0"
          diâmetro.máximo.da.copa: "0"
          altura.mínima.da.planta: "0.3"
          altura.máxima.da.planta: "0.6"
          tipo.de.raiz: "Aérea"
          profundidade.da.raiz: "0"
          tempo.de.crescimento: "5 anos"
          usada.para: "Usada em vasos"
          descrição: "Usadas em Vasos"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Lantana
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Lamiales"
          é.família.botânica: "Verbenaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Lantana camara"
          tipo.botânico: "Arbusto"
          diâmetro.mínimo.da.copa: "1"
          diâmetro.máximo.da.copa: "2"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "2"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1"
          tempo.de.crescimento: "2 anos"
          usada.para: "Ornamentação urbana e medicinal"
          descrição: "Usadas em medicina popular e jardinagem"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Alamanda
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Gentianales"
          é.família.botânica: "Apocynaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Allamanda cathartica"
          tipo.botânico: "Trepadeira"
          diâmetro.mínimo.da.copa: "2"
          diâmetro.máximo.da.copa: "3"
          altura.mínima.da.planta: "2"
          altura.máxima.da.planta: "5"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1,1"
          tempo.de.crescimento: "4 anos"
          usada.para: "Cercas vivas"
          descrição: "Usadas em Cercas vivas"
          apta.para.calçada: "Não"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Camélia
        classe: Flor
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Ericales"
          é.família.botânica: "Theaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Camellia japonica"
          tipo.botânico: "Arbusto"
          diâmetro.mínimo.da.copa: "1"
          diâmetro.máximo.da.copa: "3"
          altura.mínima.da.planta: "1"
          altura.máxima.da.planta: "3"
          tipo.de.raiz: "Fascicular (cabeleira)"
          profundidade.da.raiz: "1,2"
          tempo.de.crescimento: "5 anos"
          usada.para: "Ornamentação urbana e jardins"
          descrição: "Usadas em Jardins ornamentais"
          apta.para.calçada: "Sim"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Esmeralda
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Zoysia japonica"
          tipo.botânico: "Gramínea"
          usada.para: "Indicada para jardins residenciais e áreas com tránsito moderado"
          descrição: "Grama de folhas finas e verde-esmeralda"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Bermuda
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Cynodon dactylon"
          tipo.botânico: "Gramínea"
          usada.para: "Campos esportivos e áreas com alto tráfego"
          descrição: "Grama de folhas estreitas e crescimento rápido. No Brasil ocorre em todos os biomas Amazônia, Cerrado, Caatinga, Mata Atlântica, Pampa e Pantanal"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Batatais
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Paspalum notatum"
          tipo.botânico: "Gramínea"
          usada.para: "Indicada para grandes áreas e controle de erosão"
          descrição: "Grama de folhas rústicas e resistentes ao pisoteio"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.São.Carlos
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Axonopus compressus"
          tipo.botânico: "Gramínea"
          usada.para: "Boa para áreas sombreadas e regiões frias"
          descrição: "Grama de folhas largas e lisas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Santo.Agostinho
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Stenotaphrum secundatum"
          tipo.botânico: "Gramínea"
          usada.para: "Regiões litorâneas e tolerante à salinidade"
          descrição: "Grama de folhas lisas e verde escuro"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Coreana
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Zoysia tenuifolia"
          tipo.botânico: "Gramínea"
          usada.para: "Decorativa para jardins com pouco tráfego"
          descrição: "Grama de folhas muito finas e crescimento lento"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Japonesa
        classe: Herbácea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Asparagales"
          é.família.botânica: "Asparagaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Ophiopogon japonicus"
          tipo.botânico: "Herbácea"
          usada.para: "Ornamental para bordas e áreas sombreadas"
          descrição: "Planta herbácea perene, conhecida como grama preta ou grama do japão, usada como cobertura ornamental em jardins sombreados. Formam touceiras densas com folhas finas e brilhantes. É resistente à seca, tem 10 a 30 cm de altura"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Amendoim
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Magnoliopsida"
          é.ordem.botânica: "Fabales"
          é.família.botânica: "Fabaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Arachis repens"
          tipo.botânico: "Gramínea"
          usada.para: "Cobertura vegetal e canteiros"
          descrição: "Grama de folhagem densa com flores amarelas"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Missioneira
        classe: Gramínea
        Fatos:
          é.divisão.botânica: "Angiosperma"
          é.classe.botânica: "Liliopsida"
          é.ordem.botânica: "Poales"
          é.família.botânica: "Poaceae"
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          nome.científico: "Axonopus affinis"
          tipo.botânico: "Gramínea"
          usada.para: "Indicada para regiões de clima frio"
          descrição: "Grama de folhas largas e verde vibrante"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Solo.1
        classe: Solo.Arenoso
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Solo de drenagem rápida que pode exigir espaçamento mais próximo"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Solo.2
        classe: Solo.Argiloso
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Solo ideal com drenagem equilibrada e retenção de nutrientes"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Solo.3
        classe: Solo.Compacto
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Solo denso que pode restringir o crescimento das raízes e pode exigir espaçamento mais amplo"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sol.1
        classe: Sol.Pleno
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "6 horas ou mais de incidência de luz de sol diaria"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Sol.2
        classe: Sol.Parcial
        Fatos:
          descrição: "Indivíduo de Classe Conceitual. Não existe no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Entre 3 e 6 horas de incidência de luz de sol diaria"
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Alameda.A
        classe: Plantio.Alameda
        Fatos:
          é.composta.por: "Oiti"
          descrição: "Indivíduo Concreto de Projeto Paisagístico. É um indivíduo existente no projeto e representado por tipos Conceituais através de propriedades de objeto (ex. é.árvore Oiti)"
          data.de.plantio: "01/01/2025 0:00:00"
          data.de.poda: "-"
          descrição: "Alameda A composta de árvores Oitis plantados segundo indicação do projeto paisagístico."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Alameda.B
        classe: Plantio.Alameda
        Fatos:
          é.composta.por: "Resedá"
          descrição: "Indivíduo Concreto de Projeto Paisagístico. É um indivíduo existente no projeto e representado por tipos Conceituais através de propriedades de objeto (ex. é.árvore Resedá)"
          data.de.plantio: "01/01/2025 0:00:00"
          data.de.poda: "-"
          descrição: "Alameda B composta de árvores Resedás plantados segundo indicação do projeto paisagístico."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pérgola.Pe1
        classe: Plantio.Pérgola
        Fatos:
          é.composta.por: "Bougainville.Alice"
          descrição: "Indivíduo Concreto de Projeto Paisagístico. É um indivíduo existente no projeto e representado por tipos Conceituais através de propriedades de objeto (ex. é.trepadeira Bougainville.Alice)"
          data.de.plantio: "01/01/2025 0:00:00"
          data.de.poda: "-"
          descrição: "Pérgola.Pe1 composta com Bougainville Alice plantadas segundo o projeto paisagístico."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Pérgola.Pe2
        classe: Plantio.Pérgola
        Fatos:
          é.composta.por: "Bougainville.Alice"
          descrição: "Indivíduo Concreto de Projeto Paisagístico. É um indivíduo existente no projeto e representado por tipos Conceituais através de propriedades de objeto (ex. é.trepadeira Bougainville.Alice)"
          data.de.plantio: "01/01/2025 0:00:00"
          data.de.poda: "-"
          descrição: "Pérgola.Pe2 composta com Bougainville Alice plantadas segundo o projeto paisagístico."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

    - Indivíduo:
        nome: Grama.Jardim.01
        classe: Plantio.Gramado
        Fatos:
          é.plantado.com: "Grama.Batatais"
          descrição: "Indivíduo Concreto de Projeto Paisagístico. É um indivíduo existente no projeto e representado por tipos Conceituais através de propriedades de objeto (ex. é.grama Grama.Batatais)"
          data.de.plantio: "01/01/2025 0:00:00"
          data.de.corte: "-"
          descrição: "Área de grama plantada por indicação do projeto paisagístico."
          categoria.revit: "[ OST_Planting ]"
          classe.ifc: "[ IfcGeographicElement : IfcPlant ]"
          código.abnt: "[ 3E.02.12 ]"

---
