---
type: Infraestrutura
título: Arquivo de consulta do tema Infraestrutura
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 14/12/2026 12:07:48
---
```yaml

Ontologia:
  Informação:
          DataHora: "14/12/2026 11:58:59"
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

    - Classe: Ponto.Interno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Pontos.Cotados
      Definição:
        pt: "Pontos cotados altimétricos posicionados no interior do terreno."
        es: "Puntos de elevación colocados dentro del terreno."
        en: "Elevation points positioned inside the land."
      Elementos:
        categoria.revit: "[ OST_SitePoint ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Ponto.Perimetral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Pontos.Cotados
      Definição:
        pt: "Pontos cotados altimétricos posicionados na perimetral do terreno."
        es: "Puntos de elevación altimétricos colocados en el perímetro del terreno."
        en: "Altimetric elevation points positioned on the perimeter of the land."
      Elementos:
        categoria.revit: "[ OST_SitePointBoundary ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: Terreno.3D.Sólido
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Sólido tridimensional do terreno. Modelos de Revit acima de 2024 utilizam modelos de terreno sólido, embora ainda mantenha o esquema de malha de terreno."
        es: "Terreno sólido tridimensional. Los modelos de Revit por encima de 2024 utilizan modelos de terreno sólido, a la vez que mantienen el esquema de malla de terreno."
        en: "Three-dimensional solid terrain. Revit models above 2024 use solid terrain models, while still maintaining the terrain mesh scheme."
      Elementos:
        categoria.revit: "[ OST_Toposolid ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: Terreno.3D.Superficial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Maha tridimensional do terreno. Modelos de Revit anteriores a 2024 utilizam modelos de terreno de superfície."
        es: "Maha tridimensional del terreno. Los modelos de Revit anteriores a 2024 utilizan modelos de terreno de superficie."
        en: "Three-dimensional maha of the terrain. Revit models prior to 2024 use surface terrain models."
      Elementos:
        categoria.revit: "[ OST_Topography ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: MDT.Camada.Núcleo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Sólido tridimensional do terreno: camada núcleo."
        es: "Terreno tridimensional sólido: capa central."
        en: "Three-dimensional terrain solid: core layer."
      Elementos:
        categoria.revit: "[ OST_ToposolidStructure ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: MDT.Camada.Substrato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Sólido tridimensional do terreno: camada substrato."
        es: "Sólido tridimensional del terreno: capa de sustrato."
        en: "Three-dimensional solid of the terrain: substrate layer."
      Elementos:
        categoria.revit: "[ OST_ToposolidSubstrate ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: MDT.Camada.Membrana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Sólido tridimensional do terreno: camada membrana."
        es: "Sólido tridimensional del terreno: capa de membrana."
        en: "Three-dimensional solid of the terrain: membrane layer."
      Elementos:
        categoria.revit: "[ OST_ToposolidMembrane ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: MDT.Camada.Isolamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Sólido tridimensional do terreno: camada isolamento."
        es: "Terreno sólido tridimensional: capa de aislamiento."
        en: "Three-dimensional solid terrain: insulation layer."
      Elementos:
        categoria.revit: "[ OST_ToposolidInsulation ]"
        classe.ifc: "[ IfcGeomodel ]"

    - Classe: MDT.Camada.Superficial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Terrenos
      Definição:
        pt: "Sólido tridimensional do terreno: camada superficial."
        es: "Sólido tridimensional del terreno: capa superficial."
        en: "Three-dimensional solid of the terrain: surface layer."
      Elementos:
        categoria.revit: "[ OST_ToposolidFinish1 ]"
        classe.ifc: "[ IfcGeoslice ]"

    - Classe: Curva.de.Nível.10m
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Curvas.de.Nível
      Definição:
        pt: "Curva de nível mestras de 10 metros."
        es: "Curva de nivel de 10 metros."
        en: "10-meter level curve."
      Elementos:
        categoria.revit: "[ OST_TopographyContours : OST_ToposolidContours : OST_ToposolidSecondaryContours ]"
        classe.ifc: "[ IfcGeoslice ]"

    - Classe: Curva.de.Nível.05m
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Curvas.de.Nível
      Definição:
        pt: "Curva de nível mestras de 5 metros."
        es: "Curva de nivel de 5 metros."
        en: "5 meter level curve."
      Elementos:
        categoria.revit: "[ OST_TopographyContours : OST_ToposolidContours : OST_ToposolidSecondaryContours ]"
        classe.ifc: "[ IfcGeoslice ]"

    - Classe: Curva.de.Nível.01m
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Curvas.de.Nível
      Definição:
        pt: "Curva de nível de 1 metro."
        es: "Curva de nivel de 1 metro."
        en: "Level curve of 1 meter."
      Elementos:
        categoria.revit: "[ OST_TopographyContours : OST_ToposolidContours : OST_ToposolidSecondaryContours ]"
        classe.ifc: "[ IfcGeoslice ]"

    - Classe: Curva.de.Nível.Submétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Curvas.de.Nível
      Definição:
        pt: "Curva de nível submétrica, o seu valor deve ser menor de 1m podendo ser 5 cm, 10 cm, 25 cm, etc. Para ajustes de caixas ou postes no tereno."
        es: "Línea de contorno submétrica, su valor debe ser inferior a 1m y puede ser de 5 cm, 10 cm, 25 cm, etc. Para ajustes de cajas o postes en el suelo."
        en: "Submetric contour line, its value must be less than 1m and can be 5 cm, 10 cm, 25 cm, etc. For adjustments of boxes or poles on the ground."
      Elementos:
        categoria.revit: "[ OST_TopographyContours : OST_ToposolidContours : OST_ToposolidSecondaryContours ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Ponto.de.Sondagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Topográficos
        Niv3: Altimetrias
        Niv4: Sondagens
      Definição:
        pt: "Ponto de sondagem do terreno."
        es: "Punto de votación en tierra."
        en: "Land polling point."
      Elementos:
        categoria.revit: "[ OST_SitePoint ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Avião.de.Fuselagem.Estreita
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Avião com um corredor interno, usado em voo internacionais e de longa distância. Tipo Boeing ou AirBus."
        es: "Avión con pasillo interno, utilizado en vuelos internacionales y de larga distancia. Como Boeing o Airbus."
        en: "Airplane with an internal aisle, used in international and long-haul flights. Like Boeing or Airbus."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Avião.de.Fuselagem.Larga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Avião com dois corredores internos, usados em voos internacionais e de longa distância. Tipo Boeing ou AirBus."
        es: "Avión con dos pasillos internos, utilizado en vuelos internacionales y de larga distancia. Como Boeing o Airbus."
        en: "Airplane with two internal aisles, used on international and long-haul flights. Like Boeing or Airbus."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Avioneta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Avião de pequeno porte tipo avioneta turbohélice Cessna."
        es: "Avión pequeño tipo Cessna turbohélice."
        en: "Small aircraft type Cessna turboprop aircraft."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Jet.Executivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Jet executivo tipo Learjet."
        es: "Jet ejecutivo tipo Learjet."
        en: "Learjet type executive jet."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Drone
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Drones
      Definição:
        pt: "Drone ou UAS veículo aéreo não tripulado."
        es: "Vehículo aéreo no tripulado dron o UAS."
        en: "Drone or UAS unmanned aerial vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: UAS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Drones
      Definição:
        pt: "Drone ou UAS veículo aéreo não tripulado."
        es: "Vehículo aéreo no tripulado dron o UAS."
        en: "Drone or UAS unmanned aerial vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Vant
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Drones
      Definição:
        pt: "Drone ou UAS veículo aéreo não tripulado."
        es: "Vehículo aéreo no tripulado dron o UAS."
        en: "Drone or UAS unmanned aerial vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Helicoptero.Pistão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Helicópteros
      Definição:
        pt: "Helicóptero de pequeno porte."
        es: "Helicóptero pequeño."
        en: "Small helicopter."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Helicoptero.Turbina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aéreos
        Niv4: Helicópteros
      Definição:
        pt: "Helicóptero de grande porte."
        es: "Helicóptero grande."
        en: "Large helicopter."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Aframax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de petróleo bruto, de médio porte para rotas curtas e médias."
        es: "Buque de carga de crudo, de tamaño mediano para rutas cortas y medianas."
        en: "Crude oil cargo ship, medium-sized for short and medium routes."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Capesize
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de minério de ferro e carvão por rotas via Cabo da Boa Esperança ou Cabo Horn, pois são grandes demais para os canais de Suez e Panamá."
        es: "Buque de carga de mineral de hierro y carbón por rutas a través del Cabo de Buena Esperanza o el Cabo de Hornos, ya que son demasiado grandes para los canales de Suez y Panamá."
        en: "Cargo ship iron ore and coal by routes via Cape of Good Hope or Cape Horn, as they are too large for the Suez and Panama Canals."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Cargueiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga seca geral."
        es: "Buque de carga seca general."
        en: "General dry cargo ship."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Chinamax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Carga minério de ferro entre Brasil e China, exigem portos com infraestrutura específica."
        es: "La carga de mineral de hierro entre Brasil y China requiere puertos con infraestructura específica."
        en: "Iron ore cargo between Brazil and China require ports with specific infrastructure."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Científico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de funcionalidade científica como os Hidroceanográficos, Oceânicos ou de Apoio Antártico. "
        es: "Nave de funcionalidad científica como los Hidroceanográficos, Oceánicos ou de Apoyo Antártico. "
        en: "Ships with scientific functionality such as Hydrooceanographic, Oceanic or Antarctic Support vessels."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Clipper
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio veleiro projetado para alta velocidade, com casco estreito e três mastros altos. "
        es: "Velero diseñado para alta velocidad, con un casco estrecho y tres mástiles altos."
        en: "Sailboat designed for high speed, with a narrow hull and three high masts."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Cruzeiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio turístico tipo cruzeiro de passageiros."
        es: "Crucero turístico para pasajeros."
        en: "Tourist cruise ship for passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Handymax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de cargas variadas, equipados com guindastes próprios, ideais para portos menores."
        es: "Buque de cargas variadas, equipado con grúas propias, ideal para puertos más pequeños."
        en: "Ship of varied cargoes, equipped with its own cranes, ideal for smaller ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Handysize
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga seca geral como grãos, cimento e aço, acessam portos pequenos com infraestrutura limitada."
        es: "Los buques de carga seca general como granos, cemento y acero, acceden a puertos pequeños con infraestructura limitada."
        en: "General dry cargo ships such as grain, cement and steel, access small ports with limited infrastructure."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Militar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio militar equipado com armamento o elementos bélicos."
        es: "Buque militar o equipado con armamentos o elementos bélicos."
        en: "Military ship equipped with weapons or war elements."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Neopanamax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga geral e contêineres. Adaptados às novas eclusas do Canal do Panamá."
        es: "Buque de carga general y contenedores. Adaptado a las nuevas esclusas del Canal de Panamá."
        en: "General cargo ship and containers. Adapted to the new locks of the Panama Canal."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Panamax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de grãos, carvão e petróleo, projetados para transitar pelo Canal do Panamá."
        es: "Buque de carga de granos, carbón y petróleo, diseñado para transitar por el Canal de Panamá."
        en: "Grain, coal and oil cargo ship, designed to transit the Panama Canal."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Petroleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de petróleo bruto."
        es: "Buque de carga de petróleo crudo."
        en: "Crude oil cargo ship."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Suezmax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de petróleo bruto, projetados para o Canal de Suez."
        es: "Buque de carga de petróleo crudo, diseñado para el Canal de Suez."
        en: "Crude oil cargo ship, designed for the Suez Canal."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Superpetroleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Carga de petróleo bruto para rotas intercontinentais, exigem portos especializados."
        es: "La carga de petróleo crudo para rutas intercontinentales requiere puertos especializados."
        en: "Crude oil cargo for intercontinental routes require specialized ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Supramax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga seca como carvão e fertilizantes, semelhantes ao Handymax, mas com maior capacidade."
        es: "Barco de carga seca como carbón y fertilizante, similar al Handymax pero con mayor capacidad."
        en: "Dry cargo ship like coal and fertilizer, similar to the Handymax but with higher capacity."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Ultrapetroleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Superpetroleiros usados em rotas entre Oriente Médio, Ásia e Europa, requerem terminais dedicados."
        es: "Los superpetroleros utilizados en las rutas entre Oriente Medio, Asia y Europa requieren terminales dedicadas."
        en: "Supertankers used on routes between the Middle East, Asia and Europe, require dedicated terminals."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Aliscafo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação de alta velocidade desenhada com hydrofoils para transportar passageiros. Geralmente usada entre cidades vizinhas ou portos próximos. Pode atingir cerca de 110 km/h (60 nós)."
        es: "Embarcación de alta velocidad diseñada con hydrofoils para transportar pasajeros. Generalmente usada entre ciudades vecinas o puertos cercanos. Pode llegar a 110 km/h (60 nudos)."
        en: "High-speed vessel designed with hydrofoils to carry passengers. Usually used between neighboring cities or nearby ports. It can reach about 110 km/h (60 knots)."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Bote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo bote de pequeno tamanho."
        es: "Embarcación tipo bote de pequeno tamanho."
        en: "Small dinghy type vessel."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Catamarã
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo catamarã de dois cascos paralelos."
        es: "Embarcación tipo catamarán de dos cascos paralelos."
        en: "Catamaran-type vessel with two parallel hulls."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Ferry
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo ferry para transportar passageiros geralmente entre cidades vizinhas ou portos próximos."
        es: "Embarcación tipo ferry para transportar pasajeros generalmente entre ciudades vecinas o puertos cercanos."
        en: "A ferry-type vessel to transport passengers usually between neighboring cities or nearby ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Iate
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo iate com estrutura de cabinas completas."
        es: "Embarcación tipo yate con estructura de cabinas completas."
        en: "Yacht-type vessel with full cabin structure."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Lancha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo lancha de passeio ou esportiva."
        es: "Embarcación tipo lancha de paseo o deportiva."
        en: "Boat type boat for leisure or sport."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Offshore
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação de apóio equipada com sistemas especializados para realizar tratamentos químicos e hidráulicos em poços de petróleo offshore. Offshore Support Vessels (OSV)."
        es: "Buque de apoyo equipado con sistemas especializados para realizar tratamientos químicos e hidráulicos en pozos petroleros offshore. Offshore Support Vessels (OSV)."
        en: "Support vessel equipped with specialized systems to perform chemical and hydraulic treatments in offshore oil wells. Offshore Support Vessels (OSV)."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Rebocador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Navio de apoio para o ingresso e egresso aos portos."
        es: "Buque de apoyo para las maniobras de ingreso y egreso a los puertos."
        en: "Support ship for entry and exit to ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Veleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo veleiro de passeio ou esportivo."
        es: "Embarcación tipo velero de paseo o deportivo."
        en: "Sailboat type boat for leisure or sport."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Locomotiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos que puxa ou empurra vagões ferroviários. Podem ser elétricas, diesel-elétricas ou a vapor."
        es: "Un vehículo ferroviario pesado que tira o empuja vagones de ferrocarril. Pueden ser eléctricos, diésel-eléctricos o de vapor."
        en: "A heavy rail vehicle that pulls or pushes railway cars. They can be electric, diesel-electric or steam."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: MagLev
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Trem de levitação magnética ou Maglev. Transita numa linha elevada sobre o chão que se propulsiona pelas forças atrativas e repulsivas do magnetismo usando supercondutores. "
        es: "Tren de levitación magnética o Maglev. Viaja en una línea elevada sobre el suelo que es impulsada por las fuerzas de atracción y repulsión del magnetismo utilizando superconductores."
        en: "Magnetic or Maglev levitation train. It travels on a line elevated over the ground that is propelled by the attractive and repulsive forces of magnetism using superconductors."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Trem.Bala
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Trem Bala ou de alta velocidade. Transita em velocidades que podem chegar a 300 km/h."
        es: "Tren bala o de alta velocidad. Viaja a velocidades que pueden alcanzar los 300 km/h."
        en: "Bullet or high-speed train. It travels at speeds that can reach 300 km/h."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Trem.de.Alta.Velocidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Trem Bala ou de alta velocidade. Transita em velocidades que podem chegar a 300 km/h."
        es: "Tren bala o de alta velocidad. Viaja a velocidades que pueden alcanzar los 300 km/h."
        en: "Bullet or high-speed train. It travels at speeds that can reach 300 km/h."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Carga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar mercadorias (grãos, minérios, combustíveis, contêineres)."
        es: "Vehículo pesado para circular sobre raíles para transportar mercancías (granos, minerales, combustibles, contenedores)."
        en: "Heavy vehicle to run on rails to transport goods (grains, ores, fuels, containers)."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Dormitório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar pessoas preparado com instalações para dormir."
        es: "Vehículo ferroviario pesado para transportar personas preparadas con instalaciones para dormir."
        en: "Heavy rail vehicle to transport people prepared with sleeping facilities."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Metro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar pessoas em entornos urbanos."
        es: "Vehículo pesado para circular sobre raíles para el transporte de personas en entornos urbanos."
        en: "Heavy vehicle to run on rails to transport people in urban environments."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Monotrilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar pessoas em entornos urbanos."
        es: "Vehículo pesado para circular sobre raíles para el transporte de personas en entornos urbanos."
        en: "Heavy vehicle to run on rails to transport people in urban environments."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Passageiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar pessoas, podem ser equipados com banheiros e instalações especiais."
        es: "Los vehículos pesados para circular sobre raíles para transportar personas, pueden equiparse con aseos e instalaciones especiales."
        en: "Heavy vehicles to run on rails to transport people, can be equipped with toilets and special facilities."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.VLT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo Leve sobre Trilhos (VLT). Sistema de vagões articulados e bidirecionais para transportar pessoas no nível de entornos urbanos."
        es: "Veículo Liviano sobre Trilhos (VLT). Sistema de vagones articulados y bidireccionales para transportar personas em superficie de entornos urbanos."
        en: "Light Rail Vehicle (VLT). System of articulated and bidirectional wagons to transport people at the level of urban surroundings."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Guindaste.Lança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste de pequeno porte que pode operar por rotação e translação."
        es: "Estructura de operación tipo grúa pequeña que puede operar por rotación y desplazamiento."
        en: "Small crane type operation structure that can operate by rotation and travel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste movimentado sobre trilhos."
        es: "Estructura de operación tipo grúa movida sobre rieles."
        en: "Crane-type operation structure moved on rails."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Ponte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste em formato de pórtico."
        es: "Estructura de operación tipo grúa en formato pórtico."
        en: "Crane-type operation structure in gantry format."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Guindaste.Telescópico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Guindastes
      Definição:
        pt: "Veículo de obra tipo caminão com sistema de içamento telescópico com alcance horizontal e vertical incorporado."
        es: "Vehículo de construcción tipo camión con sistema de elevación telescópico con alcance horizontal y vertical incorporado."
        en: "Truck-type construction vehicle with telescopic lifting system with built-in horizontal and vertical reach."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Torre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste torre alta que pode operar por rotação e translação."
        es: "Estructura de operación tipo grúa torre alta que puede operar por rotación y desplazamiento."
        en: "High tower crane type operation structure which can operate by rotation and travel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Empilhadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo empilhadera para movimentação e empilhamento de paletes."
        es: "Vehículo de construcción tipo carretilla elevadora para manipulación y apilamiento de palets."
        en: "Forklift type construction vehicle for handling and stacking pallets."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Escavadeira.Hidráulica 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo escavadeira hidráulica."
        es: "Vehículo de construcción tipo excavadora hidráulica."
        en: "Hydraulic excavator type construction vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Motoniveladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo motoniveladora."
        es: "Vehículo de trabajo tipo motoniveladora."
        en: "Motor grader-type work vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Munk
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo caminão com guindaste incorporado."
        es: "Vehículo de construcción tipo camión con grúa incorporada."
        en: "Truck-type construction vehicle with built-in crane."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Retroescavadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo retroescavadeira."
        es: "Vehículo de trabajo tipo retroexcavadora."
        en: "Backhoe type work vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Trator
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Maquinários
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo trator."
        es: "Vehículo de construcción tipo tractor."
        en: "Tractor-type construction vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Caminhão.Baú
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga de produtos com capacidade elevada com caixa fechada."
        es: "Vehículo de carga de productos de alta capacidad con carrocería cerrada."
        en: "High-capacity product loading vehicle with closed body."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Tanque
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga com capacidade elevada para transportar fluídos ou combustíveis."
        es: "Vehículo de carga con una alta capacidad para transportar fluidos o combustibles."
        en: "Cargo vehicle with a high capacity to transport fluids or fuels."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Caçamba
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga com capacidade elevada para transportar e descarregar materiais a granel, como areia, brita, terra, entulho ou cascalho. A caçamba pode ser basculante."
        es: "Vehículo de carga con alta capacidad para transportar y descargar materiales a granel como arena, grava, tierra, escombros o grava. El cubo se puede volcar."
        en: "Cargo vehicle with high capacity for transporting and unloading bulk materials such as sand, gravel, earth, rubble or gravel. The bucket can be tipped."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.BiTrem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga com capacidade elevada com dois reboques (ou semirreboques) acoplados ao caminhão-trator."
        es: "Vehículo de carga de alta capacidad con dos remolques (o semirremolques) unidos al camión tractor."
        en: "High-capacity cargo vehicle with two trailers (or semi-trailers) attached to the tractor truck."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Carroceria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga com estrutura aberta ou semiaberta na parte traseira."
        es: "Vehículo de carga con estructura abierta o semiabierta en la parte trasera."
        en: "Cargo vehicle with an open or semi-open structure at the rear."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Graneleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga utilizado para transporte de grãos."
        es: "Vehículo de carga utilizado para transportar granos."
        en: "Cargo vehicle used to transport grains."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Frigorífico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo de carga utilizado para transportar cargas que precisam ser mantidas em temperaturas controladas. Essencial para garantir a cadeia do frio."
        es: "Vehículo de carga utilizado para transportar carga que necesita mantenerse a temperaturas controladas. Imprescindible para asegurar la cadena de frío."
        en: "Cargo vehicle used to transport cargo that needs to be kept at controlled temperatures. Essential to ensure the cold chain."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Trator
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo com cabine e motor para tracionar semirreboques formando um conjunto articulado."
        es: "Vehículo con cabina y motor para traccionar semirremolques formando un conjunto articulado."
        en: "Vehicle with cabin and engine to pull semi-trailers forming an articulated set."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Reboque
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo não motorizado acoplado a outro."
        es: "Vehículo no motorizado acoplado a otro."
        en: "Non-motorized vehicle coupled to another."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Semirreboque
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Carga
      Definição:
        pt: "Veículo não motorizado acoplado a outro."
        es: "Vehículo no motorizado acoplado a otro."
        en: "Non-motorized vehicle coupled to another."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Microônibus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Passageiros
      Definição:
        pt: "Veículo de transporte coletivo com até 20 passageiros."
        es: "Vehículo de transporte público con capacidad para 20 pasajeros."
        en: "Public transport vehicle with up to 20 passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Ônibus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Passageiros
      Definição:
        pt: "Veículo de transporte coletivo com mais de 20 passageiros."
        es: "Vehículo de transporte público con más de 20 pasajeros."
        en: "Public transport vehicle with more than 20 passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Ônibus.BRT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Passageiros
      Definição:
        pt: "Veículo de transporte coletivo tipo Sistema Bus Rapid Transit (BRT). Sistema de ônibus urbano de alta capacidad que opera en carriles exclusivos."
        es: "Vehículo de transporte público del sistema Bus Rapid Transit (BRT). Sistema de autobuses urbanos de alta capacidad que opera sobre rieles exclusivos."
        en: "Bus Rapid Transit (BRT) system public transport vehicle. High capacity urban bus system that operates on exclusive rails."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Veículo.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Passageiros
      Definição:
        pt: "Veículos adaptados para funções específicas como ambulância, carro de bombeiro, transporte escolar, etc."
        es: "Vehículos adaptados para funciones específicas como ambulancia, camión de bomberos, transporte escolar, etc."
        en: "Vehicles adapted for specific functions such as ambulance, fire engine, school transport, etc."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Veículo.Misto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Transporta.Passageiros
      Definição:
        pt: "Veículo que transporta cargas e passageiros simultaneamente."
        es: "Vehículo que transporta carga y pasajeros simultáneamente."
        en: "Vehicle that transports cargo and passengers simultaneously."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Bicicleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.2R
      Definição:
        pt: "Veículo aberto de duas rodas alinhadas, movido pelo esforço do próprio usuário por meio de pedais."
        es: "Un vehículo abierto con dos ruedas alineadas, movido por el propio esfuerzo del usuario mediante pedales."
        en: "An open vehicle with two aligned wheels, moved by the user's own effort by means of pedals."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Motocicleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.2R
      Definição:
        pt: "Veículo aberto e motorizado de duas rodas."
        es: "Vehículo abierto y motorizado de dos ruedas."
        en: "Open, motorized two-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Motoneta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.2R
      Definição:
        pt: "Veículo aberto e motorizado de duas rodas."
        es: "Vehículo abierto y motorizado de dos ruedas."
        en: "Open, motorized two-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Triciclo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.3R
      Definição:
        pt: "Veículo aberto e motorizado de três rodas."
        es: "Vehículo abierto y motorizado de tres ruedas."
        en: "Open, motorized three-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Automóvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.4R
      Definição:
        pt: "Com peso bruto total (PBT) de até 3.500 kg são classificados como leves. Veículo leve para transporte de até 5 passageiros."
        es: "Vehículo ligero para transportar hasta 5 pasajeros."
        en: "With a total gross weight (GVW) of up to 3,500 kg, they are classified as light. Light vehicle for transporting up to 5 passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Caminhonete
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.4R
      Definição:
        pt: "Com peso bruto total (PBT) de até 3.500 kg são classificados como leves. Veículo misto com cabine e caçamba."
        es: "Vehículo mixto con cabina y cubo."
        en: "With a total gross weight (GVW) of up to 3,500 kg, they are classified as light. Mixed vehicle with cabin and bucket."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Camioneta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.4R
      Definição:
        pt: "Com peso bruto total (PBT) de até 3.500 kg são classificados como leves. Similar ao automóvel, mas com compartimento de carga."
        es: "Similar al coche, pero con un compartimento de carga."
        en: "With a total gross weight (GVW) of up to 3,500 kg, they are classified as light. Similar to the car, but with a cargo compartment."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Quadriciclo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Veiculos.de.Transporte
        Niv3: Terrestres
        Niv4: Veículos.4R
      Definição:
        pt: "Veículo aberto e motorizado de quatro rodas."
        es: "Vehículo abierto y motorizado de cuatro ruedas."
        en: "Open, motorized four-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Aeroporto.Internacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Aeroporto Internacional deve ter infraestrutura para voos internacionais, com alfândega, imigração e controle sanitário."
        es: "El Aeropuerto Internacional debe contar con infraestructura para vuelos internacionales, con control aduanero, migratorio y sanitario."
        en: "International Airport must have infrastructure for international flights, with customs, immigration and sanitary control."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Aeroporto.Regional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Aeroporto Regional servem áreas menores do território, conectando cidades médias e pequenas a grandes centros."
        es: "Los aeropuertos regionales sirven a áreas más pequeñas del territorio, conectando ciudades medianas y pequeñas con grandes centros."
        en: "Regional airports serve smaller areas of the territory, connecting medium and small cities to large centers."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Aeroporto.Doméstico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Aeroporto Doméstico atendem apenas voos dentro do território nacional."
        es: "El aeropuerto nacional solo sirve vuelos dentro del territorio nacional."
        en: "Domestic Airport only serves flights within the national territory."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Aeroporto.Militar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Aeroporto Militar. utilizados exclusivamente pelas Forças Armadas para fins estratégicos, treinamento, transporte de tropas e equipamentos."
        es: "Aeropuerto Militar. utilizado exclusivamente por las Fuerzas Armadas con fines estratégicos, entrenamiento, transporte de tropas y equipo."
        en: "Military Airport. used exclusively by the Armed Forces for strategic purposes, training, troop transport, and equipment."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Aeroclub
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Centro de formação e treinamento de pilotos civis, com fins práticos ou recreativos. Precisa ser autorizado pela Agência Nacional de Aviação Civil (ANAC) para operar legalmente."
        es: "Un centro para la educación y capacitación de pilotos civiles, con fines prácticos o recreativos. Necesita ser autorizado por la Agencia Nacional de Aviación Civil (ANAC) para operar legalmente."
        en: "A center for the education and training of civilian pilots, for practical or recreational purposes. It needs to be authorized by the National Civil Aviation Agency (ANAC) to operate legally."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Pista.de.Pouso.e.Decolagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "A pista de pouso e decolagem compreende a área retangular, definida em terra, preparada para pousos e decolagens de aeronaves. Regulamento Brasileiro de Aviação Civil (RBAC)."
        es: "La pista de aterrizaje y despegue comprende el área rectangular, definida en tierra, preparada para los aterrizajes y despegues de las aeronaves. Reglamento de Aviación Civil Brasileña (RBAC)."
        en: "The landing and takeoff runway comprises the rectangular area, defined on land, prepared for aircraft landings and takeoffs. Brazilian Civil Aviation Regulation (RBAC)."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Pista.Auxiliar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Pistas auxiliares permitem deslocamentos de aeronaves antes de decolar ou depois de pousar e agilizar o seu tráfego em solo."
        es: "Las pistas auxiliares permiten que las aeronaves se muevan antes de despegar o después de aterrizar y aceleran su tráfico en tierra."
        en: "Auxiliary runways allow aircraft to move before taking off or after landing and speed up their traffic on the ground."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Heliporto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Um Heliporto deve estar preparado para operar helicópteros com infraestrutura de pista de pouso, hangares, abastecimento, sala de embarque, controle de tráfego aéreo, manutenção, segurança e logística."
        es: "Un helipuerto debe estar preparado para operar helicópteros con infraestructura de pista de aterrizaje, hangares, abastecimiento de combustible, sala de embarque, control de tráfico aéreo, mantenimiento, seguridad y logística."
        en: "A Heliport must be prepared to operate helicopters with airstrip infrastructure, hangars, fueling, departure lounge, air traffic control, maintenance, security and logistics."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Heliponto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Aerovias
        Niv4: Aeródromos
      Definição:
        pt: "Área destinada exclusivamente ao pouso e decolagem de helicópteros."
        es: "Zona destinada exclusivamente al aterrizaje y despegue de helicópteros."
        en: "Area intended exclusively for helicopter landing and takeoff."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcDistributionSystemWATERSUPPLY ]"

    - Classe: Ferrovia.AV
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Sistema de ferrovia projetada para transitar em alta velocidade. "
        es: "Sistema ferroviario diseñado para viajar a alta velocidad."
        en: "Railway system designed to travel at high speed."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Ferrovia.Radial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia que parte de uma cidade capital em direção aos extremos do país."
        es: "Ferrocarril que parte de una ciudad capital hacia los extremos del país."
        en: "A railway that starts from a capital city towards the extremes of the country."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Ferrovia.NS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia que cruza um país no sentido Norte-Sul."
        es: "Un ferrocarril que cruza un país en dirección Norte-Sur."
        en: "A railroad that crosses a country in a North-South direction."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Ferrovia.EW
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia que cruza um país no sentido Leste-Oeste."
        es: "Un ferrocarril que cruza un país en dirección Este-Oeste."
        en: "A railroad that crosses a country in an East-West direction."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Ferrovia.Diagonal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia que cruza um país com orientação nordeste-sudoeste ou noroeste-sudeste."
        es: "Un ferrocarril que cruza un país con orientación noreste-suroeste o noroeste-sureste."
        en: "A railroad that crosses a country with a northeast-southwest or northwest-southeast orientation."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Ferrovia.Ligação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia que conecta ferrovias entre si ou a localidades específicas."
        es: "Un ferrocarril que conecta los ferrocarriles entre sí o con localidades específicas."
        en: "A railroad that connects railroads to each other or to specific localities."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Metrovia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia urbana. Geralmente subterrânea, mas pode ter trechos no nível urbano."
        es: "Ferrocarril urbano. Generalmente bajo tierra, pero puede tener tramos a nivel urbano."
        en: "Urban railway. Usually underground, but may have stretches at the urban level."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Metrovia.VLT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Ferrovia urbana para VLT. Opera na superfície urbana e cumpre requisitos de acessibilidade. "
        es: "Ferrocarril urbano para VLT. Opera en la superficie urbana cumpliendo requisitos de accesibilidad. "
        en: "Urban railway to VLT. It operates on the urban surface and meets accessibility requirements."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Monotrilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Sistema ferroviário em que os veículos circulam sobre um único trilho elevado que serve tanto de guia quanto de suporte estrutural."
        es: "Un sistema ferroviario en el que los vehículos circulan sobre un solo carril elevado que sirve de guía y de soporte estructural."
        en: "A railway system in which vehicles run on a single elevated rail that serves as both a guide and a structural support."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Túnel.Ferroviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovia
      Definição:
        pt: "Túnel para passagem de ferrovia."
        es: "Túnel ferroviario."
        en: "Tunnel for railroad passage."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.Central
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação central da linha. Grandes estações tipo Central do Brasil, Leopoldina ou Retiro. "
        es: "Estación terminal de la línea. Grandes estaciones de trenes como la Central do Brasil, Leopoldina o Retiro. "
        en: "Central station of the line. Large stations such as Central do Brasil, Leopoldina or Retiro."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.Terminal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação terminal da linha."
        es: "Estación terminal de la línea."
        en: "Line terminal station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.de.Transferência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação de transferência do mesmo modal."
        es: "Estación de transferencia de pasajeros del mismo modal."
        en: "Transfer station of the same modal."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.Intermodal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação de transferência multimodal."
        es: "Estación de transferencia de pasajeros multimodal."
        en: "Multimodal transfer station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.de.Trem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação de trem."
        es: "Estación de tren."
        en: "Train station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.de.Metro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação de metro."
        es: "Estación de metro."
        en: "Metro station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.de.VLT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação de VLT."
        es: "Estación de VLT."
        en: "Light rail station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.de.Monotrilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Estações
      Definição:
        pt: "Estação de monotrilho."
        es: "Estación de monotrilho."
        en: "Monorail station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Trilho.de.Bitola.Métrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Trilho ferroviário projetado com a distância interna entre trilhos de 1000 mm. "
        es: "Rieles ferroviarios diseñados con distancia interna entre rieles de 1000 mm."
        en: "Rail designed with the internal distance between rails of 1000 mm."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Trilho.de.Bitola.Internacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Trilho ferroviário projetado com a distância interna entre trilhos de 1435 mm. "
        es: "Rieles ferroviarios diseñados con distancia interna entre rieles de 1435 mm."
        en: "Rail designed with the internal distance between rails of 1435 mm."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Trilho.de.Bitola.Irlandesa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Trilho ferroviário projetado com a distância interna entre trilhos de 1600 mm. "
        es: "Rieles ferroviarios diseñados con distancia interna entre rieles de 1600 mm."
        en: "Rail designed with the internal distance between rails of 1600 mm."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Trilho.de.Bitola.Mista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Trilho ferroviário projetado com bitola Internacional e Irlandesa. "
        es: "Rieles ferroviarios diseñados con ancho internacional e irlandés."
        en: "Railway track designed with International and Irish gauge."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRail ]"

    - Classe: Trilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "O componente básico da ferrovia sobre o qual os trens circulam."
        es: "El componente básico del ferrocarril por el que circulan los trenes."
        en: "The basic component of the railroad on which trains run."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRail ]"

    - Classe: Trilho.Lâmina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Pode se referir à borda cortante ou perfil do trilho, usado em contextos técnicos."
        es: "Puede referirse al filo o perfil del riel, utilizado en contextos técnicos."
        en: "It can refer to the cutting edge or profile of the rail, used in technical contexts."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRail ]"

    - Classe: Trilho.de.Contenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Trilho adicional colocado ao lado do trilho principal em curvas fechadas para evitar descarrilamento."
        es: "Rieles adicionales colocados junto al riel principal en giros bruscos para evitar descarrilamientos."
        en: "Additional rail placed next to the main rail on sharp turns to prevent derailment."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRail ]"

    - Classe: Trilho.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Similar ao checkrail, protege contra descarrilamentos, especialmente em pontes e cruzamentos."
        es: "Al igual que el control de velocidad, protege contra descarrilamientos, especialmente en puentes y cruces."
        en: "Similar to checkrail, it protects against derailments, especially at bridges and crossings."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRail ]"

    - Classe: Trilho.Dentado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Usado em ferrovias de cremalheira, onde locomotivas sobem inclinações íngremes com engrenagens."
        es: "Se utiliza en ferrocarriles de cremallera, donde las locomotoras suben pendientes pronunciadas con engranajes."
        en: "Used on cogwheel railways, where locomotives climb steep inclines with gears."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRail ]"

    - Classe: Trilho.Fixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Parte do trilho que permanece fixa em aparelhos de mudança de via (AMV), contra a qual o trilho móvel se apoia."
        es: "Parte del carril que permanece fijo en los desvíos, contra el que descansa el carril móvil."
        en: "Part of the rail that remains fixed on turnouts, against which the moving rail rests."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.AMV
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Trecho que permite ao trem mudar de trilho, como em cruzamentos ou desvios."
        es: "Una sección que permite que el tren cambie de vía, como en cruces o desvíos."
        en: "A section that allows the train to change tracks, such as at crossings or detours."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Bloqueador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Equipamento que impede o movimento de trens em determinadas condições."
        es: "Equipos que impiden la circulación de trenes bajo ciertas condiciones."
        en: "Equipment that prevents the movement of trains under certain conditions."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Descarrilador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Dispositivo de segurança que força o trem a sair dos trilhos em caso de emergência."
        es: "Dispositivo de seguridad que obliga al tren a salirse de las vías en caso de emergencia."
        en: "Safety device that forces the train off the tracks in the event of an emergency."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Cruz
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Peça metálica onde os trilhos se cruzam em aparelhos de mudança de via."
        es: "Pieza metálica donde los rieles se cruzan en los desvíos."
        en: "Metal piece where the rails intersect in turnouts."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Lâmina.Desviadora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Parte móvel de um Aparelho de Mudança de Via (AMV) que direciona o trem para diferentes trilhos."
        es: "Parte móvil de un Aparato de Mudanza de Vía (AMV) que dirige el tren hacia diferentes ramales de vías."
        en: "Moving part of a Turnout Device (AMV) that directs the train to different tracks."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Dormente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Peça transversal que sustenta os trilhos e distribui a carga ao lastro."
        es: "Pieza transversal que soporta los rieles y distribuye la carga al balasto."
        en: "Transverse piece that supports the rails and distributes the load to the ballast."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Regulador.de.Velocidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Equipamento que controla a velocidade dos trens, geralmente via sinalização."
        es: "Equipos que controlan la velocidad de los trenes, generalmente a través de la señalización."
        en: "Equipment that controls the speed of trains, usually via signaling."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Batente.Via
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Ponto final de um trecho ferroviário, onde termina o traçado."
        es: "Punto final de un tramo ferroviario, donde termina la ruta."
        en: "End point of a railway section, where the route ends."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcTrackElement ]"

    - Classe: Trilho.Batente.Veícular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Trilhos
      Definição:
        pt: "Dispositivo físico que impede o movimento além de um ponto seguro."
        es: "Un dispositivo físico que impide el movimiento más allá de un punto seguro."
        en: "A physical device that prevents movement beyond a safe point."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Componente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Elementos individuais que compõem a via férrea, como trilhos e dormentes."
        es: "Elementos individuales que componen el ferrocarril, como rieles y durmientes."
        en: "Individual elements that make up the railroad, such as rails and sleepers."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Cancela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Cancela ferroviária dispositivo de segurança instalado em passagens de nível local onde a linha férrea cruza vias urbanas ou rurais."
        es: "Dispositivo de seguridad de barrera ferroviaria instalado en pasos a nivel locales donde la línea ferroviaria cruza vías urbanas o rurales."
        en: "Railway barrier safety device installed at local level crossings where the railway line crosses urban or rural tracks."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Berma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Área lateral à ferrovia, onde ficam equipamentos, sinalização e infraestrutura. Faixa de serviço."
        es: "Zona junto a la vía férrea, donde se ubican los equipos, la señalización y la infraestructura. Faja de servício."
        en: "Area next to the railroad, where equipment, signaling and infrastructure are located. Service range."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Aerea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Partes aéreas da ferrovia, como sinalizadores, eletrificação dos fios ferroviários, etc."
        es: "Partes aéreas del ferrocarril, como señalizadores, electrificación de cables ferroviarios, etc."
        en: "Aerial parts of the railway, such as signallers, electrification of railway wires, etc."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Superestrutura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Elementos como postes, sinais, caixas de controle ao lado dos trilhos."
        es: "Elementos como postes, señales, cajas de control junto a los rieles."
        en: "Elements such as poles, signs, control boxes next to the rails."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Subestrutura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Base da ferrovia: inclui o leito, lastro e fundações que sustentam os trilhos."
        es: "Base de ferrocarril: incluye la cama, el balasto y los cimientos que soportan las vías."
        en: "Railroad base: includes the bed, ballast, and foundations that support the tracks."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Simples
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Trecho reto e contínuo da ferrovia, sem aparelhos de mudança de via."
        es: "Tramo recto y continuo del ferrocarril, sin desvíos ni desvíos."
        en: "Straight and continuous stretch of the railroad, without switches and turnouts."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Completa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Conjunto completo de trilhos, dormentes, fixações e base."
        es: "Juego completo de rieles, durmientes, fijaciones y base."
        en: "Complete set of rails, sleepers, fixings and base."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailwayPart ]"

    - Classe: Ferrovia.Dilatação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Ferrovias
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Trecho com juntas especiais para acomodar a expansão térmica dos trilhos."
        es: "Sección con juntas especiales para acomodar la expansión térmica de los rieles."
        en: "Section with special joints to accommodate the thermal expansion of the rails."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Porto.de.Aguas.Profundas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos
      Definição:
        pt: "Complexo/instalação para receber navios de grande calado. Construído em área costeira com acesso direto ao oceano, sem necessidade de canais artificiais ou dragagens frequentes."
        es: "Complejo/instalación para actividades marinas y marítimas, que incluye carga, personas y almacenamiento."
        en: "Complex/facility to receive ships with a large draft. Built in a coastal area with direct access to the ocean, without the need for artificial channels or frequent dredging."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Porto.Marítimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos
      Definição:
        pt: "Complexo/instalação para atividades marítimas, que inclui carga, pessoas e armazenagem."
        es: "Complejo/instalación para actividades marinas y marítimas, que incluye carga, personas y almacenamiento."
        en: "Complex/facility for maritime activities, which includes cargo, people and storage."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Base.Naval
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos
      Definição:
        pt: "Complexo/instalação para atividades marítimas, que inclui carga, pessoas e armazenagem."
        es: "Complejo/instalación para actividades de uso exclusivo das Forças Armadas. Base utilizada pela Marinha."
        en: "Complex/facility for maritime activities, which includes cargo, people and storage."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Porto.Fluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos
      Definição:
        pt: "Complexo/instalação para atividades fluviais, que inclui carga, pessoas e armazenagem."
        es: "Complejo/instalación para actividades fluviales, que incluye carga, personas y almacenamiento."
        en: "Complex/facility for river activities, which includes cargo, people and storage."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Dispositivo.de.Amarração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Dispositivo de amarração é um elemento construído ativo ou passivo cuja função principal é participar da amarração."
        es: "Un dispositivo de amarre es un elemento construido activo o pasivo cuya función principal es participar en el amarre."
        en: "A lashing device is an active or passive constructed element whose primary function is to participate in the lashing."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Guincho.de.Amarração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Ganchos de amarração de liberação rápida - um dispositivo ativo usado para proteger uma embarcação e fornecer liberação automatizada."
        es: "Ganchos de amarre de liberación rápida: un dispositivo activo que se utiliza para asegurar una embarcación y proporcionar una liberación automática."
        en: "Quick release mooring hooks – an active device used to secure a vessel and provide automated release."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Cabeço.de.Amarração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Poste curto e grosso no convés de um navio ou no cais, ao qual a corda do navio pode ser presa para manter a embarcação segura e estável durante a atracação. A distância entre eles pode variar de 5 a 10 metros."
        es: "Poste corto y grueso en la cubierta o muelle de un barco denominado bita, al que se puede sujetar la cuerda del barco para mantenerlo estable durante el atraque. La distancia entre las bitas puede variar de 5 a 10 metros."
        en: "Short, thick post on a ship's deck or quayside, to which the ship's rope can be attached to keep the vessel safe and stable during berthing. The distance between them can vary from 5 to 10 meters."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Cabrestante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Dispositivo mecânico motorizado usado para aplicar uma carga de tensionamento aos cabos de amarração para melhorar a estabilidade da embarcação."
        es: "Un dispositivo mecánico motorizado utilizado para aplicar una carga de tensión a las líneas de amarre para mejorar la estabilidad de la embarcación."
        en: "A motorized mechanical device used to apply a tensioning load to mooring lines to improve the stability of the vessel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Esticador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Dispositivo mecânico usado para aplicar uma carga de tensionamento aos cabos de amarração para melhorar a estabilidade da embarcação."
        es: "Un dispositivo mecánico utilizado para aplicar una carga de tensión a las líneas de amarre para mejorar la estabilidad de la embarcación."
        en: "A mechanical device used to apply a tensioning load to mooring lines to improve the stability of the vessel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Amarra.de.Vácuo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Dispositivo de amarração que usa sucção a vácuo como o principal método de fixação da embarcação."
        es: "Dispositivo de amarre que utiliza la succión al vacío como método principal para asegurar la embarcación."
        en: "Mooring device that uses vacuum suction as the primary method of securing the vessel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Amarra.Magnética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Dispositivo de amarração que usa ímãs como o principal método de proteger a embarcação."
        es: "Un dispositivo de amarre que utiliza imanes como método principal para asegurar la embarcación."
        en: "A mooring device that uses magnets as the primary method of securing the vessel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Ligação.SafeCom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Amarração
      Definição:
        pt: "Sistema de Ligação SafeCom Ship-to-Shore (SSL) é um sistema de comunicação de segurança utilizado para a transferência de líquidos e gases perigosos."
        es: "El sistema de conexión SafeCom Ship-to-Shore (SSL) es un sistema de comunicación de seguridad utilizado para la transferencia de líquidos y gases peligrosos."
        en: "SafeCom Ship-to-Shore (SSL) Connection System is a security communication system used for the transfer of hazardous liquids and gases."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Quebra.Ondas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Defesas
      Definição:
        pt: "Linha onde há diminuição da enrgia das ondas de mar."
        es: "Línea donde hay una disminución de la energía de las olas del mar."
        en: "Line where there is a decrease in the energy of the sea waves."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Quebra.Mar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Defesas
      Definição:
        pt: "Estrutura construída para proteger a costa, portos ou áreas urbanas da força das ondas e das correntes marítimas, pode ser paralela ou perpendicular à costa."
        es: "Una estructura construida para proteger la costa, los puertos o las zonas urbanas de la fuerza de las olas y las corrientes marinas, puede ser paralela o perpendicular a la costa."
        en: "A structure built to protect the coast, ports or urban areas from the force of waves and sea currents, it can be parallel or perpendicular to the coast."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Costa.Defesa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Defesas
      Definição:
        pt: "Dispositivo de proteção que absorve o impacto entre o navio e o cais."
        es: "Dispositivo de protección que absorve el impacto entre el navio y el muelle."
        en: "Protection device that absorbs the impact between the ship and the quay."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Costa.Contenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Defesas
      Definição:
        pt: "Estrutura defensiva marinha feita de terraplenagem, alvenaria e rocas."
        es: "Estructura defensiva marina hecha de terraplenes, mampostería y rocas."
        en: "Marine defensive structure made of earthworks, masonry and rocks."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Dique.Seco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Docas
      Definição:
        pt: "A doca seca é uma câmara fechada (por portão) que permite o escoamento da água para a construção."
        es: "El dique seco es una cámara cerrada (por compuerta) que permite el drenaje de agua hacia el interior del edificio."
        en: "The dry dock is a closed chamber (by gate) that allows the drainage of water into the building."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Doca.Flutuante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Docas
      Definição:
        pt: "Elemento espacial que engloba uma doca seca flutuante e auxiliares laterais do cais de apoio."
        es: "Elemento espacial que engloba un dique seco flotante y auxiliares de muelle de apoyo lateral."
        en: "Space element that encompasses a floating dry dock and lateral support quay auxiliaries."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Maré.Alta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel que representa a elevação da linha d'água na maré alta."
        es: "Nivel que representa la elevación de la línea de flotación en pleamar."
        en: "Level that represents the elevation of the waterline at high tide."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Maré.Baixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel que representa a elevação da linha d'água na maré baixa."
        es: "Nivel que representa la elevación de la línea de flotación en bajamar."
        en: "Level that represents the elevation of the waterline at low tide."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Flotação.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel que representa a parte acima da linha d'água média definida dentro da área do sítio."
        es: "Nivel que representa la parte por encima de la línea de flotación media definida dentro del área del emplazamiento."
        en: "Level that represents the part above the average waterline defined within the site area."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Flotação.Inferior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel que representa a parte abaixo da linha d'água média definida dentro da área do sítio."
        es: "Nivel que representa la parte por debajo de la línea de flotación media definida dentro del área del emplazamiento."
        en: "Level that represents the part below the average waterline defined within the site area."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Nível.Operacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel que representa a profundidade mínima operacional."
        es: "Nivel que representa la profundidad mínima operacional."
        en: "Level that represents the minimum operating depth."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Nível.de.Piso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel que representa o piso de trabalho do cais, onde se encontram os trilhos de guindastes e as pessoas trabalhando."
        es: "Nivel que representa la superficie de trabajo de elevación del muelle para su colocación."
        en: "Level that represents the working floor of the pier, where the crane rails and the people working are located."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Nível.Hidrográfico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Níveis
      Definição:
        pt: "Nivel de referência fornecido por levantamento hidrográfico do porto."
        es: "Nivel de referencia obtenido por levantamiento hidrográfico del puerto."
        en: "Reference level provided by hydrographic survey of the port."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Infra.Portuária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Instalação marítima representa qualquer estrutura ou entidade importante que seja específica para os portos e águas."
        es: "La instalación marina representa cualquier estructura o entidad importante que sea específica de puertos y aguas."
        en: "Marine facility represents any major structure or entity that is specific to ports and waters."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Praia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Cordilheira de areia que se eleva ligeiramente acima da superfície do mar e corre aproximadamente paralela à costa."
        es: "Una cadena montañosa de arena que se eleva ligeramente por encima de la superficie del mar y corre aproximadamente paralela a la costa."
        en: "A mountain range of sand that rises slightly above the surface of the sea and runs roughly parallel to the coast."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Hidroelevador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Tipo de instalação de recuperação de lançamento de embarcações, também conhecida como doca de elevação hidráulica, onde os navios são levantados."
        es: "Un tipo de instalación de recuperación de lanzamiento de embarcaciones, también conocida como muelle de elevación hidráulico, donde se levantan los barcos."
        en: "A type of vessel launch recovery facility, also known as a hydraulic lifting dock, where ships are lifted."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Dolfin
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Local para a amarração de embarcações sem contato com a margem da costa."
        es: "Lugar para amarrar embarcaciones sin contacto con la orilla de la costa."
        en: "Place for mooring vessels without contact with the shore of the coast."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Pier
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Local para a amarração de embarcações acompanhada de elementos de carga e descarga de produtos ou pessoas posicionada perpendicular à costa."
        es: "Lugar para el amarre de embarcaciones acompañado de elementos para carga y descarga de productos o personas posicionadas perpendicularmente a la costa."
        en: "Place for the mooring of vessels accompanied by elements for loading and unloading products or people positioned perpendicular to the coast."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Cais
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Local para a amarração de embarcações acompanhada de elementos de carga e descarga de produtos ou pessoas posicionada paralela à costa."
        es: "Lugar para el amarre de embarcaciones acompañado de elementos para carga y descarga de productos o personas posicionados paralelos a la costa."
        en: "Place for the mooring of vessels accompanied by elements for loading and unloading products or people positioned parallel to the coast."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Cais.Berço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Espaço d'agua que ocupa o navio ao atracar no cais. A parede submersa e o leito devem ser projetados para minimizar os processos de eroção e sedimentação."
        es: "Espacio de agua ocupado por el barco al atracar en el muelle. La pared sumergida y el lecho subacuático deben diseñarse para minimizar los procesos de erosión y sedimentación."
        en: "Water space that the ship occupies when it docks at the pier. The submerged wall and bed should be designed to minimize erosion and sedimentation processes."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Elevador.de.Navio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Tipo de instalação de recuperação de lançamento de embarcações, onde os navios são levantados verticalmente para fora da água."
        es: "Un tipo de instalación de recuperación de lanzamiento de embarcaciones, donde los barcos se levantan verticalmente fuera del agua."
        en: "A type of vessel launch recovery facility, where ships are lifted vertically out of the water."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Eclusa.de.Navio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Instalação usada para levantar e abaixar barcos, navios e outras embarcações entre trechos de água."
        es: "Instalación utilizada para subir y bajar botes, barcos y otras embarcaciones entre tramos de agua."
        en: "Facility used to raise and lower boats, ships, and other vessels between stretches of water."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Estaleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Instalação costeira / à beira-mar onde os navios são construídos e reparados."
        es: "Instalación costera / frente al mar donde se construyen y reparan los barcos."
        en: "Coastal/waterfront facility where ships are built and repaired."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Lançamento.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Instalação para o lançamento dinâmico ou recuperação de uma embarcação utilizando uma rampa inclinada e gravitação."
        es: "Instalación para el lanzamiento dinámico o recuperación de una embarcación utilizando una rampa inclinada y gravitación."
        en: "Installation for the dynamic launch or recovery of a vessel using an inclined ramp and gravitation."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Lançamento.Recuperação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Subconjunto de instalações para a função de lançamento ou recuperação de navios."
        es: "Subconjunto de instalaciones para la función de botadura o recuperación del buque."
        en: "Subset of facilities for the ship launching or recovery function."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Câmara
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Parte espacial longitudinal de uma via navegável ou instalação portuária que forma a câmara represada."
        es: "La parte espacial longitudinal de una vía fluvial o instalación portuaria que forma la cámara represada."
        en: "The longitudinal spatial part of a waterway or port facility that forms the dammed chamber."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Núcleo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Parte espacial lateral que subdivide a estrutura central de uma instalação, como um quebra-mar."
        es: "Una parte espacial lateral que subdivide la estructura central de una instalación, como un rompeolas."
        en: "A lateral spatial part that subdivides the central structure of a facility, such as a breakwater."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Crista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Parte espacial lateral que forma a área da crista do quebra-mar ou aterro onde estruturas adicionais."
        es: "Parte espacial lateral que forma el área de la cresta del rompeolas o terraplén donde se encuentran las estructuras adicionales."
        en: "Lateral spatial part that forms the area of the ridge of the breakwater or embankment where additional structures."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Comporta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Parte espacial longitudinal de uma hidrovia ou instalação portuária que forma o portão, a estrutura de suporte."
        es: "La parte espacial longitudinal de una vía fluvial o instalación portuaria que forma la puerta, la estructura de soporte."
        en: "The longitudinal spatial part of a waterway or port facility that forms the gate, the supporting structure."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Contenedor.de.Carga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Partes
      Definição:
        pt: "Estrutura retangular metálica padronizada usada principalmente para o transporte de mercadorias."
        es: "Estructura rectangular metálica estandarizada utilizada principalmente para el transporte de mercancías."
        en: "Standardized metal rectangular structure mainly used for the transportation of goods."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Barlavento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Parte espacial da estrutura que está no lado exposto ao vento predominante."
        es: "Parte espacial de la estructura que está del lado expuesto al viento predominante."
        en: "Spatial part of the structure that is on the side exposed to the prevailing wind."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Sotavento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Parte espacial da estrutura que é protegida do vento predominante."
        es: "Parte espacial de la estructura que está protegida del viento dominante."
        en: "Spatial part of the structure that is protected from the prevailing wind."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.Aquática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Região que cobre o campo de água de um porto. Inclui os canais navegáveis e não navegáveis."
        es: "Región que cubre el campo de agua de un puerto. Incluye canales navegables y no navegables."
        en: "Region that covers the water field of a port. It includes navigable and non-navigable canals."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.Terrestre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Região ou parte lateral da instalação que cobre o campo terrestre de instalação à beira-mar, como um cais."
        es: "Región o parte lateral de la instalación que cubre el campo terrestre de la instalación junto al mar, como un muelle."
        en: "Region or side part of the facility that covers the onshore field of seaside installation, such as a wharf."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.Navegável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Região que cobre o campo de água dos canais navegáveis do porto."
        es: "Región que cubre el campo de agua de los canales navegables del puerto."
        en: "Region that covers the water field of the harbor's navigable canals."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.de.Estocagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Espaço coberto tipo galpão ou armazen para armazenamento de carga."
        es: "Espacio cubierto tipo galpón o almacén para almacenamiento de carga."
        en: "Covered space such as shed or storage for cargo storage."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.de.Pátio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Espaço externo de armazenamento de carga."
        es: "Espacio descubierto tipo patio para almacenamiento de carga."
        en: "External cargo storage space."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.de.Operação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Parte espacial da região que representa uma divisão funcional projetada para operação."
        es: "Parte espacial de la región que representa una división funcional diseñada para la operación."
        en: "Spatial part of the region that represents a functional division designed for operation."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.de.Fabricação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Parte espacial da região que forma uma subdivisão de instalação para fins de fabricação."
        es: "Parte espacial de la región que forma una subdivisión de la instalación con fines de fabricación."
        en: "Spatial part of the region that forms a subdivision of facility for manufacturing purposes."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcZone : IfcSpatialZone ]"

    - Classe: Zona.de.Transbordo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Portos.Zonas
      Definição:
        pt: "Parte espacial da região que representa uma área livre usada para a transferência e movimentação de embarcações."
        es: "Parte espacial de la región que representa un área libre utilizada para la transferencia y el movimiento de buques."
        en: "Spatial part of the region that represents a free area used for the transfer and movement of vessels."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Bóia.de.Navegação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Boia que auxilia a navegação marítima, usada para orientar embarcações, delimitar canais, indicar perigos ou áreas especiais. Padronizadas pelo sistema IALA (International Association of Marine Aids to Navigation and Lighthouse Authorities)."
        es: "Boya que asiste a la navegación marítima, utilizada para guiar embarcaciones, delimitar canales, indicar peligros o áreas especiales. Estandarizado por el sistema IALA (International Association of Marine Aids to Navigation and Lighthouse Authorities)."
        en: "Buoy that assists maritime navigation, used to guide vessels, delimit channels, indicate hazards or special areas. Standardized by the IALA (International Association of Marine Aids to Navigation and Lighthouse Authorities) system."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment : OST_LightingDevices ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Fundeadouro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Parte espacial da região que representa uma área gerenciada para o ancoradouro de embarcações que aguardam espaço no porto."
        es: "Parte espacial de la región que representa un área gestionada para el fondeo de buques que esperan espacio en el puerto."
        en: "Spatial part of the region that represents a managed area for the anchorage of vessels waiting for space in the port."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Atracadouro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Parte espacial longitudinal de uma via navegável ou instalação portuária que fornece instalações para a atracação."
        es: "Parte espacial longitudinal de una vía fluvial o instalación portuaria que proporciona instalaciones para el atraque."
        en: "Longitudinal spatial part of a waterway or port facility that provides facilities for berthing."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Canal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Curso de água artificial construído geralmente, para unir rios, lagos ou mares e muitas vezes de um tamanho adequado."
        es: "Curso de agua artificial generalmente construido para unir ríos, lagos o mares y, a menudo, de un tamaño adecuado."
        en: "Artificial watercourse usually built to join rivers, lakes or seas and often of an appropriate size."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Canal.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Parte espacial longitudinal de uma via navegável ou instalação portuária que cobre a aproximação."
        es: "La parte espacial longitudinal de una vía fluvial o instalación portuaria que cubre la aproximación."
        en: "The longitudinal spatial part of a waterway or port facility covering the approach."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Canal.Navegável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Curso de água navegável natural (como um rio) que precisa ser gerenciado ou ter melhorias aplicadas."
        es: "Curso de agua navegable natural (como un río) que necesita ser gestionado o tener mejoras aplicadas."
        en: "Natural navigable watercourse (such as a river) that needs to be managed or have improvements applied."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Via.Navegável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Subconjunto de instalações que têm a função principal de fornecer uma área navegável de água."
        es: "Subconjunto de instalaciones que tienen la función principal de proporcionar un área de agua navegable."
        en: "Subset of facilities that have the primary function of providing a navigable area of water."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Elemento.de.Navegação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Elemento de navegação é um elemento construído ativo ou passivo cuja função principal é fornecer navegação."
        es: "Un elemento de navegación es un elemento construido activo o pasivo cuya función principal es proporcionar navegación."
        en: "A navigation element is an active or passive constructed element whose primary function is to provide navigation."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Farol
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Estrutura vertical fixa que serve como uma marca de navegação, para mostrar recifes ou outros perigos, ou fornecer."
        es: "Estructura vertical fija que sirve como marca de navegación, para mostrar arrecifes u otros peligros, o para proporcionar."
        en: "Fixed vertical structure that serves as a navigational mark, to show reefs or other hazards, or to provide."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment : OST_LightingDevices ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Bóia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Hidrovias
        Niv4: Via.de.Navegação
      Definição:
        pt: "Estrutura flutuante ancorada que serve como uma marca de navegação, para mostrar recifes ou outros perigos."
        es: "Estructura flotante anclada que sirve como marca de navegación, para mostrar arrecifes u otros peligros."
        en: "Anchored floating structure that serves as a navigational mark, to show reefs or other hazards."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment : OST_LightingDevices ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Central.Rodoviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Estações.Rodoviárias
      Definição:
        pt: "Estação terminal de ônibus interurbanos. "
        es: "Terminal de autobuses interurbanos."
        en: "Intercity bus terminal station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Terminal.Rodoviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Estações.Rodoviárias
      Definição:
        pt: "Estação terminal de ônibus interurbanos. "
        es: "Terminal de autobuses interurbanos."
        en: "Intercity bus terminal station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Estação.Rodoviária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Estações.Rodoviárias
      Definição:
        pt: "Estação de ônibus. "
        es: "Estación de autobús."
        en: "Bus station."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Ponto.de.Ônibus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Estações.Rodoviárias
      Definição:
        pt: "Ponto de ônibus urbano. "
        es: "Parada de autobús urbano."
        en: "Urban bus stop."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Parada.de.Ônibus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Estações.Rodoviárias
      Definição:
        pt: "Parada de ônibus urbano. "
        es: "Parada de autobús urbano."
        en: "City bus stop."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Estrada.Vicinal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias locais, em geral municipais, não pavimentadas de uma pista e de padrão técnico modesto."
        es: "Carreteras locales, generalmente municipales, sin pavimentar con un carril y de modesto nivel técnico."
        en: "Local roads, generally municipal, unpaved with one lane and of modest technical standard."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Rodovia.Vicinal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias locais, em geral municipais, pavimentadas de uma pista e de padrão técnico modesto."
        es: "Carreteras locales, generalmente municipales, pavimentadas con un solo carril y de modesto nivel técnico."
        en: "Local roads, generally municipal, paved with one lane and of modest technical standard."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Viela.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias urbana pavimentadas de uma pista com largura de 6 a 9 metros."
        es: "Vías urbanas pavimentadas de un carril con un ancho de 6 a 9 metros."
        en: "Paved urban roads of one lane with a width of 6 to 9 meters."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Rua.Local.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias urbana pavimentadas de uma pista com largura de 9 a 12 metros. "
        es: "Vías urbanas pavimentadas de un carril con un ancho de 9 a 12 metros."
        en: "Paved urban roads of one lane with a width of 9 to 12 meters."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Rua.Coletora.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias urbana pavimentadas de uma ou duas pista com larguras de 12 a 18 metros."
        es: "Vías urbanas pavimentadas de uno o dos carriles con anchos de 12 a 18 metros."
        en: "Paved urban roads of one or two lanes with widths of 12 to 18 meters."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Avenida.Arterial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias urbanas pavimentadas de grande fluxo de veículos e transporte público com largura de 20 a 30 metros."
        es: "Vías urbanas pavimentadas con un gran flujo de vehículos y transporte público con un ancho de 20 a 30 metros."
        en: "Paved urban roads with a large flow of vehicles and public transport with a width of 20 to 30 meters."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Avenida.Expressa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Vias urbanas de alta velocidade com separação de faixas de 30 a 60 metros."
        es: "Vías urbanas de alta velocidad con separación de carriles de 30 a 60 metros."
        en: "High-speed urban roads with separation of lanes from 30 to 60 meters."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Corredor.BRT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Vias
      Definição:
        pt: "Via urbana exclusiva para operação do BRT."
        es: "Vía urbana exclusiva para operación del BRT."
        en: "Exclusive urban road for BRT operation."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Faixa.de.Rolamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Faixas
      Definição:
        pt: "Faixa utilizada por veiculos."
        es: "Carril utilizado por vehículos."
        en: "Lane used by vehicles."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Calçada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Faixas
      Definição:
        pt: "Parte da via pública destinada ao trânsito de pedestres posicionada ao lado das faixas de rolamento. Para o projeto pode ser consultado o Caderno Calçadas Cariocas e a Norma NBR 9050, que trata da acessibilidade em espaços urbanos."
        es: "Parte de la vía pública destinada al tráfico peatonal colocada junto a los carriles. Para el proyecto se puede consultar el Cuaderno de Aceras Carioca y la Norma NBR 9050, que trata sobre la accesibilidad en espacios urbanos."
        en: "Part of the public road intended for pedestrian traffic positioned next to the lanes. For the project, the Carioca Sidewalks Notebook and the NBR 9050 Standard, which deals with accessibility in urban spaces, can be consulted."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Ciclofaixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Faixas
      Definição:
        pt: "Faixa para ciclistas integrada à faixa de rolamento e delimitapa por faixa pintada no asfalto. É menos segura que a cliclovia."
        es: "Carril para ciclistas integrado en el carril y delimitado por un carril pintado sobre el asfalto. Es menos seguro que la ciclovia."
        en: "Lane for cyclists integrated into the lane and delimited by a lane painted on the asphalt. It is less safe than the cyclovia."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: Ciclovia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Faixas
      Definição:
        pt: "Via exclusiva para circulação de bicicletas, separada fisicamente das faixas de veículos motorizados."
        es: "Carril exclusivo para la circulación de bicicletas, separado físicamente de los carriles para vehículos motorizados."
        en: "Exclusive lane for bicycle circulation, physically separated from the motor vehicle lanes."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcKerb ]"

    - Classe: Meio.Fio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Faixas
      Definição:
        pt: "Elemento que separa a pista de rolamento dos veículos do passeio de pedestres com altura inferior a 35 cm."
        es: "Elemento que separa la calzada de los vehículos de acera peatonal con una altura inferior a 35 cm."
        en: "Element that separates the road from the pedestrian sidewalk vehicles with a height of less than 35 cm."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Contenção.Perfil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Proteções
      Definição:
        pt: "Perfi L padrão ABNT, engastado na estrutura, com a função de proteção lateral da pista rodoviária."
        es: "Perfil estándar ABNT, empotrado en la estructura, con la función de protección lateral del carril de carretera."
        en: "ABNT standard profile, embedded in the structure, with the function of lateral protection of the road lane."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Contenção.Cortina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Proteções
      Definição:
        pt: "Elemento com altura superior a 1,5 m, engastado na superestrutura que funciona para evitar a queda do veículo da ponte ou viaduto sobre vias metroviárias e ferroviárias."
        es: "Elemento con una altura superior a 1,5 m, empotrado en la superestructura que funciona para evitar que el vehículo caiga del puente o viaducto sobre las vías del metro y del ferrocarril."
        en: "Element with a height of more than 1.5 m, embedded in the superstructure that works to prevent the vehicle from falling from the bridge or viaduct over subway and railway tracks."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Contenção.Guardacorpo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Proteções
      Definição:
        pt: "Elemento contínuo ou vazado de proteção do pedestre na borda do passeio."
        es: "Elemento continuo o hueco de protección peatonal en el borde de la acera."
        en: "Continuous or hollow element of pedestrian protection on the edge of the sidewalk."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Contenção.GuardaRail
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: Proteções
      Definição:
        pt: "Elemento contínuo de proteção lateral na borda da estrada de alta velocidade."
        es: "Elemento de protección lateral continuo en el borde de la carretera de alta velocidad."
        en: "Continuous side protection element at the edge of the high-speed road."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcBridge ]"

    - Classe: Edifício.Garagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE
      Definição:
        pt: "Obra de Arte Especial - Edificações com qualquer planta, de vários andares, com rampas de acesso ou elevadores destinados ao estacionamento de veículos leves, para circulação em baixa velocidade."
        es: "Edificios de cualquier planta, de varias plantas, con rampas de acceso o ascensores destinados al estacionamiento de vehículos ligeros, para la circulación a baja velocidad."
        en: "Buildings with any floor, with several floors, with access ramps or elevators intended for the parking of light vehicles, for low-speed circulation."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBearing ]"

    - Classe: Passarela.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE
      Definição:
        pt: "Obra de Arte Especial - Estrutura elevada e longilínea, destinada a que os pedestres possam transpor obstáculos naturais e/ou artificiais. Exclusivamente para pedestres e/ou ciclistas."
        es: "Estructura elevada y alargada, destinada a que los peatones superen obstáculos naturales y/o artificiales. Exclusivo para peatones y/o ciclistas."
        en: "Elevated and elongated structure, intended for pedestrians to overcome natural and/or artificial obstacles. Exclusively for pedestrians and/or cyclists."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Ponte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE
      Definição:
        pt: "Obra de Arte Especial - Estrutura sujeita a ação de carga em movimento, com posicionamento variável, aqui chamada de carga móvel, utilizada para transpor um obstáculo natural (rio, córrego, vale etc.)."
        es: "Estructura sometida a la acción de la carga en movimiento, con posicionamiento variable, aquí llamada carga móvil, utilizada para superar un obstáculo natural (río, arroyo, valle, etc.)."
        en: "Structure subject to the action of load in motion, with variable positioning, here called mobile load, used to overcome a natural obstacle (river, stream, valley, etc.)."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBridge ]"

    - Classe: Túnel.Acuático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE
      Definição:
        pt: "Obra de Arte Especial - Passagem subfluvial ou marítima que permite o deslocamento de pessoas, veículos ou trens."
        es: "Paso subfluvial o marítimo que permita el movimiento de personas, vehículos o trenes."
        en: "Subfluvial or maritime passage that allows the movement of people, vehicles or trains."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Túnel.Terrestre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE
      Definição:
        pt: "Obra de Arte Especial - Passagem subterrânea que permite o deslocamento de pessoas, veículos ou trens através de obstáculos naturais ou urbanos."
        es: "Paso subterráneo que permite que las personas, los vehículos o los trenes se muevan a través de obstáculos naturales o urbanos."
        en: "An underpass that allows people, vehicles, or trains to move through natural or urban obstacles."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Viaduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE
      Definição:
        pt: "Obra de Arte Especial - Estrutura elevada para que os veículos possam transpor um obstáculo artificial como uma avenida, rodovia etc."
        es: "Estructura elevada para que los vehículos puedan superar un obstáculo artificial como una avenida, autopista, etc."
        en: "Elevated structure so that vehicles can overcome an artificial obstacle such as an avenue, highway, etc."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBridge ]"

    - Classe: OAE.Aparelho.Apóio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Tipo de elemento estrutural geralmente utilizado para transmitir as cargas do tabuleiro para o pilone."
        es: "Parte de una obra de arte especial: Un tipo de elemento estructural generalmente utilizado para transmitir las cargas desde la plataforma hasta el pilón."
        en: "Part of a Special Work of Art: A type of structural element generally used to transmit the loads from the deck to the pylon."
      Elementos:
        categoria.revit: "[ OST_BridgeBearings ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Arco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Estrutura de concreto em arco para sustentação da ponte."
        es: "Parte de una obra de arte especial: estructura de hormigón arqueada para soportar el puente."
        en: "Part of a Special Work of Art: Arched concrete structure to support the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeArches ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Contraventamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Contraventamento da ponte."
        es: "Parte de una obra de arte especial: el arriostramiento del puente."
        en: "Part of a Special Artwork: Bracing of the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeFramingCrossBracing ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Defesa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Elemento de defesa estrutural da obra de Arte Especial."
        es: "Parte de una Obra de Arte Especial: Elemento de defensa estructural de la obra de Arte Especial."
        en: "Part of a Special Work of Art: Element of structural defense of the work of Special Art."
      Elementos:
        categoria.revit: "[ OST_PierWalls ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: OAE.Diafragma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Paredes no sentido transversal da ponte."
        es: "Parte de una obra de arte especial: Muros en la dirección transversal del puente."
        en: "Part of a Special Work of Art: Walls in the transverse direction of the bridge."
      Elementos:
        categoria.revit: "[ OST_PierWalls ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Drenagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Elemento de drenagem d'água na ponte."
        es: "Parte de una obra de arte especial: elemento de drenaje de agua en el puente."
        en: "Part of a Special Work of Art: Water drainage element on the bridge."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSign ]"

    - Classe: OAE.Encontro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Estrutura de encontro entre a rede viaria e as cabeceiras da ponte. "
        es: "Parte de una obra de arte especial: Estructura donde la red de carreteras se encuentra con las cabezas de los puentes."
        en: "Part of a Special Work of Art: Structure where the road network meets the bridge heads."
      Elementos:
        categoria.revit: "[ OST_ApproachSlabs ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Estaca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Estacas de fundação da ponte."
        es: "Parte de una obra de arte especial: pilotes de cimentación de puentes."
        en: "Part of a Special Artwork: Bridge foundation piles."
      Elementos:
        categoria.revit: "[ OST_PierPiles ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Estai
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Cabos de sustentação de uma ponte estaiada."
        es: "Parte de una obra de arte especial: Cables de soporte de un puente atirantado."
        en: "Part of a Special Work of Art: Support cables of a cable-stayed bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeCables ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Fundação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Blocos de fundação da ponte."
        es: "Parte de una obra de arte especial: bloques de cimentación de puentes."
        en: "Part of a Special Artwork: Bridge Foundation Blocks."
      Elementos:
        categoria.revit: "[ OST_PierCaps ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Elemento de iluminação tipo poste de luz."
        es: "Parte de una obra de arte especial: elemento de iluminación similar a una farola."
        en: "Part of a Special Artwork: Lamppost-like lighting element."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: OAE.Junta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Junta de dilatação viária do tabuleiro."
        es: "Parte de una obra de arte especial: Junta de expansión de carretera de la plataforma."
        en: "Part of a Special Work of Art: Road expansion joint of the deck."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcFlowTerminal ]"

    - Classe: OAE.Leito
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Camada de contrapiso da faixa de rolamento do tabuleiro."
        es: "Parte de una obra de arte especial: Capa de subsuelo de la calzada del tablero."
        en: "Part of a Special Work of Art: Subfloor layer of the deck carriageway."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcRoadPart ]"

    - Classe: OAE.Longarina.de.Bordo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Vigas principais no sentido longitudinal no bordo da ponte."
        es: "Parte de una obra de arte especial: vigas principales en dirección longitudinal en el borde del puente."
        en: "Part of a Special Work of Art: Main beams in the longitudinal direction at the edge of the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeGirders ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Longarina.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Vigas principais no sentido longitudinal internas da ponte."
        es: "Parte de una obra de arte especial: vigas principales en la dirección longitudinal dentro del puente."
        en: "Part of a Special Work of Art: Main beams in the longitudinal direction inside the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeGirders ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Mastro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Estrutura vertical metálica acima do tabuleiro para sustentação dos cabos da ponte."
        es: "Parte de una obra de arte especial: Estructura metálica vertical sobre el tablero para soportar los cables del puente."
        en: "Part of a Special Work of Art: Vertical metallic structure above the deck to support the bridge cables."
      Elementos:
        categoria.revit: "[ OST_BridgeTowers ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Pilone
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Pilares de sustentação do tabuleiro também denominados Cais."
        es: "Parte de una obra de arte especial: pilares que sostienen la cubierta también llamada muelle."
        en: "Part of a Special Work of Art: Pillars supporting the deck also called Pier."
      Elementos:
        categoria.revit: "[ OST_PierColumns ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Rolamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Camada de asfalto da faixa de rolamento do tabuleiro."
        es: "Parte de una obra de arte especial: Capa de asfalto de la pista de la carretera de la tabla."
        en: "Part of a Special Work of Art: Asphalt layer of the road track of the deck."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: OAE.Sinalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Elemento de sinalização tipo placas de informação."
        es: "Parte de una obra de arte especial: placas de información tipo elemento de señalización."
        en: "Part of a Special Work of Art: Signage element type information plates."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcLightFixture ]"

    - Classe: OAE.Tabuleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Segmentos do tabuleiro da ponte. os segmentoss podem ser separados por juntas de construção ou de dilatação."
        es: "Parte de una obra de arte especial: Segmentos del tablero del puente. Los segmentos se pueden separar mediante juntas de construcción o de dilatación."
        en: "Part of a Special Artwork: Segments of the bridge deck. The segments can be separated by construction or expansion joints."
      Elementos:
        categoria.revit: "[ OST_BridgeDecks ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Torre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Estrutura vertical de concreto acima do tabuleiro para sustentação dos cabos da ponte."
        es: "Parte de una obra de arte especial: Estructura vertical de hormigón sobre el tablero para soportar los cables del puente."
        en: "Part of a Special Work of Art: Vertical concrete structure above the deck to support the bridge cables."
      Elementos:
        categoria.revit: "[ OST_BridgeTowers ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Transversina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Vigas no sentido transversal da ponte."
        es: "Parte de una obra de arte especial: vigas en la dirección transversal del puente."
        en: "Part of a Special Work of Art: Beams in the transverse direction of the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeFraming ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Treliça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Modais
        Niv3: Rodovias
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial - Treliças da ponte."
        es: "Parte de una obra de arte especial: cerchas de puentes."
        en: "Part of a Special Artwork: Bridge trusses."
      Elementos:
        categoria.revit: "[ OST_BridgeFramingTrusses ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: Rede.de.Agua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Fornecedoras
      Definição:
        pt: "Sistema de rede de fornecimento de água potável."
        es: "Suministro de agua potable."
        en: "Drinking water supply network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemCONVEYING ]"

    - Classe: Rede.de.Substâncias
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Fornecedoras
      Definição:
        pt: "Sistema de rede de fornecimento de substâncias (combustíveis, por exemplo)."
        es: "Suministro de sustancias."
        en: "A network system for the supply of substances (e.g. fuels)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemFUEL ]"

    - Classe: Rede.de.Combustíveis
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Fornecedoras
      Definição:
        pt: "Sistema de rede de fornecimento de combustíveis."
        es: "Suministro de combustibles."
        en: "Fuel supply network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"

    - Classe: Rede.de.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Fornecedoras
      Definição:
        pt: "Sistema de rede de fornecimento de gás."
        es: "Suministro de gas."
        en: "Gas supply network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemOPERATIONAL ]"

    - Classe: Rede.de.Operacionalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Fornecedoras
      Definição:
        pt: "Sistema de substâncias operacionais (combustíveis, líquidos hospitalares, etc.)."
        es: "Suministro de líquidos operativos."
        en: "System of operational substances (fuels, hospital fluids, etc.)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemSTORMWATER ]"

    - Classe: Rede.de.Tormenta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Coletoras
      Definição:
        pt: "Sistema urbano de águas pluviais (aguas de tormentas que correm pela superfície urbana)."
        es: "Sistema de aguas pluviales urbanas (aguas pluviales que atraviesan la superficie urbana)."
        en: "Urban rainwater system (storm water that runs across the urban surface)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemWASTEWATER ]"

    - Classe: Rede.de.Agua.Residual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Coletoras
      Definição:
        pt: "Sistema de aguas de reciclagem (água que foi afetada negativamente por influência antropogênica)."
        es: "Sistema de agua de reciclaje (agua que ha sido afectada negativamente por la influencia antropogénica)."
        en: "Recycling water system (water that has been negatively affected by anthropogenic influence)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemSEWAGE ]"

    - Classe: Rede.de.Esgoto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Coletoras
      Definição:
        pt: "Sistema urbano de coleta de esgotos."
        es: "Sistema colector de aguas residuales urbanas."
        en: "Urban sewage collection system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDISPOSAL ]"

    - Classe: Rede.de.Descartes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Coletoras
      Definição:
        pt: "Sistema de rede de esgoto de substâncias (substâncias especiais, por exemplo)."
        es: "Sistema de alcantarillado para sustancias (sustancias especiales, por ejemplo)."
        en: "Sewage system for substances (special substances, for example)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemHAZARDOUS ]"

    - Classe: Rede.de.Hospitalares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Fluídos
        Niv4: Redes.Coletoras
      Definição:
        pt: "Sistema de rede de gás ou líquido hospitalar."
        es: "Sistema de red de gas o líquido hospitalario."
        en: "Hospital gas or liquid network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.Alta.Tensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Transmissão
      Definição:
        pt: "Linha elétrica de transmissão de Alta Tensão com mais de 69 kV."
        es: "Línea eléctrica de transmisión de Alta Tensión con más de 69 kV."
        en: "High Voltage transmission power line with more than 69 kV."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Torre.de.Transmissão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Transmissão
      Definição:
        pt: "Estrutura metálica de suporte da linha elétrica de transmissão de Alta Tensão com mais de 69 kV."
        es: "Estructura metálica de soporte de la línea eléctrica de transmisión de Alta Tensión con más de 69 kV."
        en: "Metal support structure of the High Voltage transmission power line with more than 69 kV."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.MT.Nua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Estrutura física dos circuitos de distribuição de EE. Postes, suportes com isoladores e condutores nus de alumínio ou cobre sobre isoladores de pino ou bastão em cruzetas de concreto."
        es: "Estructura física de los circuitos de distribución de EE. Postes, soportes con aislantes y conductores desnudos de aluminio o cobre sobre aisladores de pasador o varilla sobre crucetas de hormigón."
        en: "Physical structure of EE distribution circuits. Posts, supports with insulators and bare conductors of aluminum or copper on pin or rod insulators on concrete crossarms."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.MT.Multiplex
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Estrutura física dos circuitos de distribuição de EE. Postes, suportes com isoladores e condutores de alumínio cobertos por uma camada de isolamento, agrupados em feixes."
        es: "Estructura física de los circuitos de distribución de EE. Postes, soportes con aislantes y conductores de aluminio recubiertos por una capa de aislamiento, agrupados en paquetes."
        en: "Physical structure of EE distribution circuits. Poles, supports with insulators and aluminium conductors covered by a layer of insulation, grouped in bundles."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.MT.Compacta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Estrutura física dos circuitos de distribuição de EE compactas. Postes, suportes com isoladores e condutores de alumínio cobertos por uma camada de isolamento, agrupados em feixes."
        es: "Estructura física de los circuitos de distribución de EE compactos. Postes, soportes con aislantes y conductores de aluminio recubiertos por una capa de aislamiento, agrupados en paquetes."
        en: "Physical structure of compact EE distribution circuits. Poles, supports with insulators and aluminium conductors covered by a layer of insulation, grouped in bundles."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Poste.de.Concreto.Circular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Consultar NBR 8451. Poste de concreto de seção circular para conduzir rede elétrica aérea de Média Tensão."
        es: "Véase NBR 8451. Poste de hormigón de sección circular para conducir la red eléctrica aérea de media tensión."
        en: "See NBR 8451. Circular section concrete pole to conduct Medium Voltage overhead power grid."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Poste.de.Concreto.DT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Consultar NBR 8451. Poste de concreto de seção Duplo Tê (DT) para conduzir rede elétrica aérea de Média Tensão."
        es: "Véase NBR 8451. Poste de hormigón de sección en T doble (DT) para conducir la red eléctrica aérea de media tensión."
        en: "See NBR 8451. Double Tee (DT) section concrete pole to conduct Medium Voltage overhead power grid."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.MT.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Rede elétrica subterrânea de Média Tensão entre 1 kV e 69 kV."
        es: "Red eléctrica subterránea de Media Tensión entre 1 kV y 69 kV."
        en: "Medium Voltage underground electrical network between 1 kV and 69 kV."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.BT.Aérea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Rede elétrica aérea de Baixa Tensão até 1.000 volts (1Kv)."
        es: "Red eléctrica aérea de baja tensión de hasta 1.000 voltios (1Kv)."
        en: "Low Voltage overhead power grid up to 1,000 volts (1Kv)."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Rede.de.BT.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Redes.de.Distribuição
      Definição:
        pt: "Rede elétrica subterrânea de Baixa Tensão até 1.000 volts (1Kv)."
        es: "Red eléctrica subterránea de baja tensión hasta 1.000 voltios (1Kv)."
        en: "Low Voltage underground electrical network up to 1,000 volts (1Kv)."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Ponto.de.Entrega
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Conexões.de.EE
      Definição:
        pt: "Consultar Norma NBR 5410. Ponto de conexão do sistema elétrico da empresa distribuidora de eletricidade com a instalação elétrica da(s) unidade(s) consumidora(s) e que delimita as responsabilidades da distribuidora, definidas pela autoridade reguladora."
        es: "Consulte la norma NBR 5410. Punto de conexión del sistema eléctrico de la empresa distribuidora de electricidad con la instalación eléctrica de la(s) unidad(es) consumidora(s) y que delimita las responsabilidades de la distribuidora, definidas por la autoridad reguladora."
        en: "Consult NBR 5410 Standard. Point of connection of the electrical system of the electricity distribution company with the electrical installation of the consumer unit(s) and which delimits the responsibilities of the distributor, defined by the regulatory authority."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Ponto.de.Entrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Conexões.de.EE
      Definição:
        pt: "Consultar Norma NBR 5410. Ponto em que uma linha externa penetra na edificação."
        es: "Consulte la norma NBR 5410. Punto en el que una línea externa penetra en el edificio."
        en: "Consult NBR 5410 Standard. Point at which an external line penetrates the building."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Esquema.TN
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Conexões.de.EE
      Definição:
        pt: "Consultar Norma NBR 5410. Ponto da alimentação diretamente aterrado, sendo as massas ligadas a esse ponto através de condutores de proteção. São consideradas três variantes de esquema TN, de acordo com a disposição do condutor neutro e do condutor de proteção: esquema TN-S, o condutor neutro e o condutor de proteção são distintos; esquema TN-C-S, as funções de neutro e de proteção são combinadas em um único condutor; esquema TN-C, as funções de neutro e de proteção são combinadas em um único condutor, na totalidade do esquema."
        es: "Consulte la norma NBR 5410. El punto de suministro está directamente conectado a tierra, con las masas conectadas a este punto por conductores de protección. Se consideran tres variantes del esquema TN, de acuerdo con la disposición del conductor neutro y el conductor de protección: esquema TN-S, el conductor neutro y el conductor de protección son distintos; Las funciones de esquema, neutro y protección de TN-C-S se combinan en un solo conductor; En el esquema TN-C, las funciones de neutro y protección se combinan en un solo conductor en todo el esquema."
        en: "Consult NBR 5410 Standard. The point of the supply is directly grounded, with the masses connected to this point by protective conductors. Three variants of TN scheme are considered, according to the arrangement of the neutral conductor and the protective conductor: TN-S scheme, the neutral conductor and the protective conductor are distinct; TN-C-S scheme, neutral and protection functions are combined in a single conductor; In the TN-C scheme, the neutral and protection functions are combined in a single conductor in the entire scheme."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Esquema.TT
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Conexões.de.EE
      Definição:
        pt: "Consultar Norma NBR 5410. Ponto de alimentação diretamente aterrado, estando as massas da instalação ligadas a eletrodo(s) de aterramento eletricamente distinto(s) do eletrodo de aterramento da alimentação"
        es: "Consulte la norma NBR 5410. Punto de suministro conectado a tierra directamente, con las tierras de instalación conectadas a los electrodos de puesta a tierra eléctricamente distintos del electrodo de puesta a tierra del suministro"
        en: "Consult NBR 5410 Standard. Directly grounded supply point, with the installation grounds connected to grounding electrode(s) electrically distinct from the grounding electrode of the supply"
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

    - Classe: Esquema.TI
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Conexões.de.EE
      Definição:
        pt: "Consultar Norma NBR 5410. Todas as partes vivas são isoladas da terra ou um ponto da alimentação é aterrado através de impedância. As massas da instalação são aterradas. "
        es: "Consulte la norma NBR 5410. Todas las partes vivas están aisladas de la tierra o un punto de alimentación está conectado a tierra mediante impedancia. Las masas de la instalación están conectadas a tierra."
        en: "Consult NBR 5410 Standard. All living parts are isolated from the earth or a feed point is grounded via impedance. The masses of the installation are grounded."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"

    - Classe: Rede.Pública.de.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Iluminação
        Niv4: Redes.de.Iluminação
      Definição:
        pt: "Rede elétrica de iluminação pública urbana."
        es: "Red eléctrica de alumbrado público urbano."
        en: "Urban public lighting electrical network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemSIGNAL ]"

    - Classe: Rede.Pública.de.Sinalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Iluminação
        Niv4: Redes.de.Iluminação
      Definição:
        pt: "Rede elétrica de sinalização pública urbana (Sinais de trânsito e totems)."
        es: "Red eléctrica de señalización pública urbana (señales de tráfico y tótems)."
        en: "Urban public signaling electrical network (traffic signals and totems)."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"

    - Classe: Rede.Fibra.Ótica.Aérea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Fibra.Ótica
      Definição:
        pt: "Rede de Fibra Ótica aérea."
        es: "Red Aérea de Fibra Óptica."
        en: "Aerial Fiber Optic Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"

    - Classe: Rede.Fibra.Ótica.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Fibra.Ótica
      Definição:
        pt: "Rede de telefonia subterrânea."
        es: "Red telefónica subterránea."
        en: "Underground telephone network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemDATA ]"

    - Classe: Rede.de.Dados.Aérea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Dados
      Definição:
        pt: "Rede dados lógica aérea."
        es: "Lógica de sobrecarga de datos de red."
        en: "Network data overhead logic."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemDATA ]"

    - Classe: Rede.de.Dados.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Dados
      Definição:
        pt: "Rede dados lógica subterrânea."
        es: "Lógica subterránea de datos de red."
        en: "Network data underground logic."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemMOBILENETWORK ]"

    - Classe: Rede.de.Dados.Ponto.de.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Dados
      Definição:
        pt: "Rede Internet Móvel aérea."
        es: "Red de Internet móvil aérea."
        en: "Aerial Mobile Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemFIXEDTRANSMISSIONNETWORK ]"

    - Classe: Rede.Net.Fixa.Aerea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Net
      Definição:
        pt: "Rede Internet Fixa aérea."
        es: "Red de Internet fija aérea."
        en: "Aerial Fixed Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemFIXEDTRANSMISSIONNETWORK ]"

    - Classe: Rede.Net.Fixa.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Net
      Definição:
        pt: "Rede Internet Fixa subterrânea."
        es: "Red de Internet fija subterránea."
        en: "Underground Fixed Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"

    - Classe: Rede.Telefonia.Aerea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Telefonia
      Definição:
        pt: "Rede de telefonia aérea."
        es: "Red de telefonía aérea."
        en: "Air telephone network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"

    - Classe: Rede.Telefonia.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.de.Telecom
        Niv4: Redes.de.Telefonia
      Definição:
        pt: "Rede de telefonia subterrânea."
        es: "Red telefónica subterránea."
        en: "Underground telephone network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"

    - Classe: Tubos.de.Aço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de aço para canalizações."
        es: "Tubo de acero para canalizaciones."
        en: "Steel pipe for plumbing."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Tubos.de.Cobre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de cobre para redes de água quente ou gás."
        es: "Tubería de cobre para redes de agua caliente o gas."
        en: "Copper pipe for hot water or gas networks."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Tubos.de.FoFo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de Ferro Fundido para redes de agua e esgoto de saneamento básico."
        es: "Tubería de hierro fundido para redes de agua y alcantarillado de saneamiento básico."
        en: "Cast Iron Pipe for water and sewage networks of basic sanitation."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Tubos.de.Latão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de latão para redes de água."
        es: "Tubería de latón para redes de agua."
        en: "Brass pipe for water networks."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Tubos.de.PEAD
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de termofusão PEAD (Polietileno de Alta Densidade)."
        es: "Tubo de termofusión de PEAD (polietileno de alta densidad)."
        en: "HDPE (High Density Polyethylene) thermofusion tube."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Tubos.de.PVC
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de PVC (Policloreto de Vinila) para redes de agua e esgoto doméstica."
        es: "Tubería de PVC (Cloruro de Polivinilo) para redes de agua y alcantarillado doméstico."
        en: "PVC (Polyvinyl Chloride) pipe for domestic water and sewage networks."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Tubos.de.PVC.O
      Hierarquia:
        Niv1: Conceitos
        Niv2: Materialidades
        Niv3: De.Tubulações
        Niv4: Materiais
      Definição:
        pt: "Tubo de PVC Orientado (Policloreto de Vinila). Material mais resistente que PVC normal para redes de água e esgoto. "
        es: "Tubería de PVC Orientada (Cloruro de Polivinilo). Material más resistente que el PVC normal para redes de agua y alcantarillado."
        en: "Oriented PVC Pipe (Polyvinyl Chloride). More resistant material than normal PVC for water and sewage networks."
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Porto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Infraestrutura
        Niv3: Infraestruturas
        Niv4: Urbanas
      Definição:
        pt: "Infraestrutura: Porto"
        es: "Infraestructura: Puerto."
        en: "Infrastructure: Port"
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Arruamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Infraestrutura
        Niv3: Infraestruturas
        Niv4: Urbanas
      Definição:
        pt: "Infraestrutura: Arruamento"
        es: "Infraestructura: Calles."
        en: "Infrastructure: Street"
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Iluminação.Pública
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Infraestrutura
        Niv3: Infraestruturas
        Niv4: Urbanas
      Definição:
        pt: "Infraestrutura: Iluminação.Pública"
        es: "Infraestructura: Iluminación pública."
        en: "Infrastructure: Public Lighting"
      Elementos:
        categoria.revit: "[ OST_PipeMaterials ]"
        classe.ifc: "[ IfcMaterial ]"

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
        nome: Portuária
        classe: Porto
        Fatos:
          descrição: "Catálogo de elementos de infrestrutura portuária."
          tema: "Brasil"
          subtema: "Porto"

    - Indivíduo:
        nome: Estrada
        classe: Arruamento
        Fatos:
          descrição: "Catálogo de elementos de infrestrutura de estradas."
          tema: "Brasil"
          subtema: "Arruamento"

    - Indivíduo:
        nome: América
        classe: Continente
        Fatos:
          descrição: "O continente americano"
          tema: "Brasil"
          subtema: "Continente"

    - Indivíduo:
        nome: América.do.Sul
        classe: SubContinente
        Fatos:
          é.dentro.de: "América"
          descrição: "Um subcontinente de América"
          tema: "Brasil"
          subtema: "SubContinente"

    - Indivíduo:
        nome: Brasil
        classe: País
        Fatos:
          é.dentro.de: "América.do.Sul"
          descrição: "É um país de América do Sul"
          tema: "Brasil"
          subtema: "País"

    - Indivíduo:
        nome: Região.Sudeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          é.agrupador.de: "Estados.do.Sudeste"
          é.lista: "Estados.do.Sudeste"
          descrição: "Região Sudeste do Brasil"
          tema: "Brasil"
          subtema: "Região"

    - Indivíduo:
        nome: Estados.do.Sudeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Lista de estados do Sudeste do Brasil"
          lista: "Sudeste:MG:ES:SP:RJ"
          tema: "Brasil"
          subtema: "Região"

    - Indivíduo:
        nome: Mata.Atlântica
        classe: Bioma
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Floresta tropical rica em biodiversidade."
          tema: "Brasil"
          subtema: "Bioma"

    - Indivíduo:
        nome: Rio.de.Janeiro.Estado
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "É um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Rio.de.Janeiro.Capital
        classe: Capital
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Região.Sudeste"
          é.agrupado.com: "Estados.do.Sudeste"
          é.capital.de: "Rio.de.Janeiro.Estado"
          descrição: "É a cidade capital do Estado de Rio de Janeiro"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: UFed33
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "RJ"
          SameAs: "Rio.de.Janeiro.Estado"
          é.agrupado.com: "Estados.do.Sudeste"
          descrição: "É um Estado da República Federativa de Brasil"
          uf: "RJ"
          nuf: "33"
          estado: "Rio de Janeiro"
          tema: "Brasil"
          subtema: "UF"

    - Indivíduo:
        nome: RJ
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed33"
          SameAs: "Rio.de.Janeiro.Estado"
          é.agrupado.com: "Estados.do.Sudeste"
          descrição: "É um Estado da República Federativa de Brasil"
          uf: "RJ"
          nuf: "33"
          estado: "Rio de Janeiro"
          tema: "Brasil"
          subtema: "UF"

    - Indivíduo:
        nome: Zona.1
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Equatorial Úmida  Clima quente e muito úmido, com pouca variação sazonal"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.2
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Tropical  Clima quente e úmido, com estação seca bem definida"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.3
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Semiárida  Clima quente e seco, com baixa precipitação e alta evaporação"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.4
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Tropical de Altitude  Clima mais ameno devido à altitude"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.5
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Subtropical Úmida  Clima de variação sazonal marcada e com temperaturas frias no inverno"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.6
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Subtropical Semiárida  Clima moderado e seco, com menor precipitação"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.7
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Tropical com Inverno Seco  Clima quente com períodos de seca no inverno"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: Zona.8
        classe: Zona.Climática
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Zona Litorânea Úmida  Clima influenciado pelo mar, com chuvas frequentes e temperaturas moderadas"
          tema: "Brasil"
          subtema: "Zona.Climática"

    - Indivíduo:
        nome: ZCL.1
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação densa e prédios altos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.2
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação densa e prédios medianos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.3
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação densa e prédios baixos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.4
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação dispersa com prédios altos e vegetação"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.5
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação dispersa com prédios medianos e vegetação"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.6
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação dispersa com prédios baixos e vegetação"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.7
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação densa de prédios baixos mas de construção leve"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.8
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação dispersa de prédios baixos de grandes superfícies"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.9
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação dispersa em áreas de solos permeáveis"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.10
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona urbanizada com ocupação de prédios industriais em funcionamento"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.A
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Areas de cobertura vegetal densa"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.B
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Areas de cobertura vegetal média"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.C
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Areas de cobertura vegetal baixa"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.D
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Areas de cobertura vegetal tipo gramíneas"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.E
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Areas de cobertura de pédras ou asfálticos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.F
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Areas de solo sem cobertura ou areias"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.G
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Espelhos de água."
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: AP.01
        classe: Area.de.Planejamento
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Area de planejamento AP 01 de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Area.de.Planejamento"

    - Indivíduo:
        nome: AP.02
        classe: Area.de.Planejamento
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Area de planejamento AP 02 de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Area.de.Planejamento"

    - Indivíduo:
        nome: AP.03
        classe: Area.de.Planejamento
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Area de planejamento AP 03 de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Area.de.Planejamento"

    - Indivíduo:
        nome: AP.04
        classe: Area.de.Planejamento
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Area de planejamento AP 04 de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Area.de.Planejamento"

    - Indivíduo:
        nome: AP.05
        classe: Area.de.Planejamento
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Area de planejamento AP 05 de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Area.de.Planejamento"

    - Indivíduo:
        nome: RA.01
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.01"
          SameAs: "RA.Portuária"
          descrição: "RA.01 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.02
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.01"
          SameAs: "RA.Centro"
          descrição: "RA.02 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.03
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.01"
          SameAs: "RA.Rio.Comprido"
          descrição: "RA.03 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.04
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.02"
          SameAs: "RA.Botafogo"
          descrição: "RA.04 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.05
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.02"
          SameAs: "RA.Copacabana"
          descrição: "RA.05 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.06
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.02"
          SameAs: "RA.Lagoa"
          descrição: "RA.06 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.07
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.01"
          SameAs: "RA.São.Cristóvão"
          descrição: "RA.07 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.08
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.02"
          SameAs: "RA.Tijuca"
          descrição: "RA.08 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.09
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.02"
          SameAs: "RA.Vila.Isabel"
          descrição: "RA.09 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.10
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Ramos"
          descrição: "RA.10 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.11
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Penha"
          descrição: "RA.11 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.12
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Inhauma"
          descrição: "RA.12 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.13
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Meier"
          descrição: "RA.13 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.14
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Irajá"
          descrição: "RA.14 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.15
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Madureira"
          descrição: "RA.15 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.16
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.04"
          SameAs: "RA.Jacarepaguá"
          descrição: "RA.16 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.17
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.05"
          SameAs: "RA.Bangu"
          descrição: "RA.17 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.18
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.05"
          SameAs: "RA.Campo.Grande"
          descrição: "RA.18 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.19
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.05"
          SameAs: "RA.Santa.Cruz"
          descrição: "RA.19 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.20
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Ilha.do.Governador"
          descrição: "RA.20 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.21
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.01"
          SameAs: "RA.Paquetá"
          descrição: "RA.21 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.22
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Anchieta"
          descrição: "RA.22 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.23
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.01"
          SameAs: "RA.Santa.Teresa"
          descrição: "RA.23 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.24
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.04"
          SameAs: "RA.Barra.da.Tijuca"
          descrição: "RA.24 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.25
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Pavuna"
          descrição: "RA.25 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.26
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.05"
          SameAs: "RA.Guaratiba"
          descrição: "RA.26 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.27
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.02"
          SameAs: "RA.Rocinha"
          descrição: "RA.27 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.28
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Jacarezinho"
          descrição: "RA.28 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.29
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Complexo.do.Alemão"
          descrição: "RA.29 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.30
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Complexo.da.Maré"
          descrição: "RA.30 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.31
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.03"
          SameAs: "RA.Vigário.Geral"
          descrição: "RA.31 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.32
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.05"
          SameAs: "RA.Realengo"
          descrição: "RA.32 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.33
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          é.dentro.de: "AP.04"
          SameAs: "RA.Cidade.de.Deus"
          descrição: "RA.33 é Região Administrativa de Rio de Janeiro em Area de Planejamento Rio.de.Janeiro.Capital"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Portuária
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Portuária"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Centro
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Centro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Rio.Comprido
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Rio.Comprido"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Botafogo
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Botafogo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Copacabana
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Copacabana"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Lagoa
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Lagoa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.São.Cristóvão
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.São.Cristóvão"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Tijuca
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Tijuca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Vila.Isabel
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Vila.Isabel"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Ramos
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Ramos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Penha
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Penha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Inhauma
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Inhauma"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Meier
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Meier"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Irajá
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Irajá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Madureira
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Madureira"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Jacarepaguá
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Jacarepaguá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Bangu
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Bangu"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Campo.Grande
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Campo.Grande"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Santa.Cruz
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Santa.Cruz"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Ilha.do.Governador
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Ilha.do.Governador"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Paquetá
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Paquetá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Anchieta
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Anchieta"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Santa.Teresa
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Santa.Teresa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Barra.da.Tijuca
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Barra.da.Tijuca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Pavuna
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Pavuna"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Guaratiba
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Guaratiba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Rocinha
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Rocinha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Jacarezinho
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Jacarezinho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Complexo.do.Alemão
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Complexo.do.Alemão"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Complexo.da.Maré
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Complexo.da.Maré"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Vigário.Geral
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Vigário.Geral"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Realengo
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Realengo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: RA.Cidade.de.Deus
        classe: Região.Administrativa
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Região Administrativa (RA) de Rio de Janeiro: RA.Cidade.de.Deus"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Região.Administrativa"

    - Indivíduo:
        nome: B.070
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.070 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.111
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.111 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.067
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.067 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.034
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.034 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.107
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.107 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.037
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.037 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.116
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.116 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.097
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.097 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.141
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.141 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.128
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.128 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.152
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.152 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.112
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.112 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.012
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.012 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.089
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.089 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.040
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.040 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.020
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.020 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.045
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.045 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.065
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.065 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.093
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.093 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.004
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.004 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.129
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.129 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.078
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.078 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.136
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.136 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.144
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.144 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.082
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.082 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.018
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.018 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.006
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.006 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.080
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.080 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.005
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.005 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.118
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.118 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.008
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.008 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.105
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.105 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.096
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.096 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.110
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.110 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.077
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.077 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.156
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.156 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.024
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.024 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.046
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.046 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.019
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.019 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.147
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.147 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.113
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.113 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.119
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.119 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.053
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.053 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.134
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.134 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.068
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.068 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.081
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.081 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.055
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.055 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.066
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.066 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.061
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.061 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.009
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.009 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.015
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.015 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.098
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.098 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.120
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.120 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.104
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.104 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.002
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.002 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.117
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.117 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.029
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.029 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.160
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.160 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.016
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.016 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.038
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.038 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.133
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.133 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.106
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.106 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.151
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.151 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.050
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.050 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.087
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.087 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.021
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.021 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.164
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.164 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.054
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.054 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.146
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.146 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.025
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.025 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.076
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.076 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.127
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.127 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.163
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.163 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.051
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.051 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.115
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.115 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.155
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.155 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.049
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.049 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.028
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.028 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.100
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.100 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.099
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.099 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.137
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.137 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.126
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.126 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.027
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.027 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.161
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.161 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.017
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.017 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.026
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.026 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.023
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.023 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.062
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.062 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.083
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.083 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.138
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.138 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.011
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.011 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.039
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.039 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.035
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.035 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.157
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.157 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.090
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.090 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.052
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.052 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.063
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.063 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.102
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.102 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.042
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.042 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.088
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.088 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.148
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.148 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.140
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.140 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.013
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.013 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.047
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.047 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.108
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.108 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.159
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.159 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.114
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.114 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.121
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.121 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.153
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.153 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.043
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.043 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.044
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.044 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.069
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.069 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.071
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.071 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.094
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.094 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.103
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.103 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.032
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.032 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.124
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.124 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.095
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.095 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.079
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.079 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.041
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.041 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.139
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.139 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.132
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.132 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.059
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.059 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.091
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.091 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.109
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.109 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.007
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.007 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.058
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.058 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.086
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.086 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.154
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.154 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.060
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.060 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.149
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.149 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.014
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.014 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.143
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.143 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.003
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.003 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.031
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.031 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.010
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.010 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.057
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.057 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.001
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.001 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.142
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.142 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.145
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.145 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.150
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.150 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.123
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.123 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.122
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.122 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.101
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.101 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.033
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.033 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.064
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.064 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.056
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.056 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.085
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.085 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.022
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.022 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.131
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.131 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.130
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.130 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.158
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.158 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.084
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.084 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.073
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.073 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.030
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.030 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.048
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.048 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.074
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.074 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.036
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.036 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.162
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.162 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.072
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.072 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.135
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.135 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.125
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.125 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.075
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.075 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: B.092
        classe: Bairro
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "B.092 é bairro de Rio de Janeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Abolição
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.070"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.070 RA.13 Abolição"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Acari
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.25"
          SameAs: "B.111"
          é.região.administrativa: "RA.25"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.111 RA.25 Acari"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Água.Santa
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.067"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.067 RA.13 Água.Santa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Alto.da.Boa.Vista
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.08"
          SameAs: "B.034"
          é.região.administrativa: "RA.08"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.034 RA.08 Alto.da.Boa.Vista"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Anchieta
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.22"
          SameAs: "B.107"
          é.região.administrativa: "RA.22"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.107 RA.22 Anchieta"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Andaraí
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.09"
          SameAs: "B.037"
          é.região.administrativa: "RA.09"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.037 RA.09 Andaraí"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Anil
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.116"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.116 RA.16 Anil"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Bancários
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.097"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.097 RA.20 Bancários"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Bangu
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.17"
          SameAs: "B.141"
          é.região.administrativa: "RA.17"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.141 RA.17 Bangu"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Barra.da.Tijuca
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.128"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.128 RA.24 Barra.da.Tijuca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Barra.de.Guaratiba
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.26"
          SameAs: "B.152"
          é.região.administrativa: "RA.26"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.152 RA.26 Barra.de.Guaratiba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Barros.Filho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.25"
          SameAs: "B.112"
          é.região.administrativa: "RA.25"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.112 RA.25 Barros.Filho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Benfica
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.07"
          SameAs: "B.012"
          é.região.administrativa: "RA.07"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.012 RA.07 Benfica"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Bento.Ribeiro
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.089"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.089 RA.15 Bento.Ribeiro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Bonsucesso
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.10"
          SameAs: "B.040"
          é.região.administrativa: "RA.10"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.040 RA.10 Bonsucesso"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Botafogo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.020"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.020 RA.04 Botafogo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Brás.de.Pina
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.11"
          SameAs: "B.045"
          é.região.administrativa: "RA.11"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.045 RA.11 Brás.de.Pina"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cachambi
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.065"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.065 RA.13 Cachambi"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cacuia
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.093"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.093 RA.20 Cacuia"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Caju
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.01"
          SameAs: "B.004"
          é.região.administrativa: "RA.01"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.004 RA.01 Caju"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Camorim
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.129"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.129 RA.24 Camorim"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Campinho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.078"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.078 RA.15 Campinho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Campo.dos.Afonsos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.32"
          SameAs: "B.136"
          é.região.administrativa: "RA.32"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.136 RA.32 Campo.dos.Afonsos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cmpo.Grande
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.18"
          SameAs: "B.144"
          é.região.administrativa: "RA.18"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.144 RA.18 Cmpo.Grande"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cascadura
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.082"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.082 RA.15 Cascadura"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Catete
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.018"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.018 RA.04 Catete"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Catumbi
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.03"
          SameAs: "B.006"
          é.região.administrativa: "RA.03"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.006 RA.03 Catumbi"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cavalcanti
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.080"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.080 RA.15 Cavalcanti"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Centro
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.02"
          SameAs: "B.005"
          é.região.administrativa: "RA.02"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.005 RA.02 Centro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cidade.de.Deus
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.33"
          SameAs: "B.118"
          é.região.administrativa: "RA.33"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.118 RA.33 Cidade.de.Deus"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cidade.Nova
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.03"
          SameAs: "B.008"
          é.região.administrativa: "RA.03"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.008 RA.03 Cidade.Nova"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cidade.Universitária
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.105"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.105 RA.20 Cidade.Universitária"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cocotá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.096"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.096 RA.20 Cocotá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Coelho.Neto
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.25"
          SameAs: "B.110"
          é.região.administrativa: "RA.25"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.110 RA.25 Coelho.Neto"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Colégio
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.14"
          SameAs: "B.077"
          é.região.administrativa: "RA.14"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.077 RA.14 Colégio"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Complexo.do.Alemão
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.29"
          SameAs: "B.156"
          é.região.administrativa: "RA.29"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.156 RA.29 Complexo.do.Alemão"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Copacabana
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.05"
          SameAs: "B.024"
          é.região.administrativa: "RA.05"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.024 RA.05 Copacabana"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cordovil
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.31"
          SameAs: "B.046"
          é.região.administrativa: "RA.31"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.046 RA.31 Cordovil"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cosme.Velho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.019"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.019 RA.04 Cosme.Velho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Cosmos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.18"
          SameAs: "B.147"
          é.região.administrativa: "RA.18"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.147 RA.18 Cosmos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Costa.Barros
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.25"
          SameAs: "B.113"
          é.região.administrativa: "RA.25"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.113 RA.25 Costa.Barros"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Curicica
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.119"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.119 RA.16 Curicica"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Del.Castilho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.12"
          SameAs: "B.053"
          é.região.administrativa: "RA.12"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.053 RA.12 Del.Castilho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Deodoro
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.32"
          SameAs: "B.134"
          é.região.administrativa: "RA.32"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.134 RA.32 Deodoro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Encantado
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.068"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.068 RA.13 Encantado"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Engenheiro.Leal
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.081"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.081 RA.15 Engenheiro.Leal"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Engenho.da.Rainha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.12"
          SameAs: "B.055"
          é.região.administrativa: "RA.12"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.055 RA.12 Engenho.da.Rainha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Engenho.de.Dentro
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.066"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.066 RA.13 Engenho.de.Dentro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Engenho.Novo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.061"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.061 RA.13 Engenho.Novo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Estácio
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.03"
          SameAs: "B.009"
          é.região.administrativa: "RA.03"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.009 RA.03 Estácio"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Flamengo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.015"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.015 RA.04 Flamengo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Freguesia.Ilha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.098"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.098 RA.20 Freguesia.Ilha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Freguesia.Jacarepaguá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.120"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.120 RA.16 Freguesia.Jacarepaguá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Galeão
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.104"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.104 RA.20 Galeão"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Gamboa
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.01"
          SameAs: "B.002"
          é.região.administrativa: "RA.01"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.002 RA.01 Gamboa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Gardênia.Azul
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.117"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.117 RA.16 Gardênia.Azul"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Gávea
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.029"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.029 RA.06 Gávea"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Gericinó
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.17"
          SameAs: "B.160"
          é.região.administrativa: "RA.17"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.160 RA.17 Gericinó"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Glória
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.016"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.016 RA.04 Glória"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Grajaú
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.09"
          SameAs: "B.038"
          é.região.administrativa: "RA.09"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.038 RA.09 Grajaú"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Grumari
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.133"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.133 RA.24 Grumari"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Guadalupe
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.22"
          SameAs: "B.106"
          é.região.administrativa: "RA.22"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.106 RA.22 Guadalupe"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Guaratiba
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.26"
          SameAs: "B.151"
          é.região.administrativa: "RA.26"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.151 RA.26 Guaratiba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Higienópolis
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.12"
          SameAs: "B.050"
          é.região.administrativa: "RA.12"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.050 RA.12 Higienópolis"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Honório.Gurgel
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.087"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.087 RA.15 Honório.Gurgel"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Humaitá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.021"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.021 RA.04 Humaitá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Ilha.de.Guaratiba
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.26"
          SameAs: "B.164"
          é.região.administrativa: "RA.26"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.164 RA.26 Ilha.de.Guaratiba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Inhaúma
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.12"
          SameAs: "B.054"
          é.região.administrativa: "RA.12"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.054 RA.12 Inhaúma"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Inhoaíba
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.18"
          SameAs: "B.146"
          é.região.administrativa: "RA.18"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.146 RA.18 Inhoaíba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Ipanema
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.025"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.025 RA.06 Ipanema"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Irajá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.14"
          SameAs: "B.076"
          é.região.administrativa: "RA.14"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.076 RA.14 Irajá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Itanhangá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.127"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.127 RA.24 Itanhangá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jabour
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.17"
          SameAs: "B.163"
          é.região.administrativa: "RA.17"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.163 RA.17 Jabour"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jacaré
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.051"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.051 RA.13 Jacaré"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jacarepaguá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.115"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.115 RA.16 Jacarepaguá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jacarezinho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.28"
          SameAs: "B.155"
          é.região.administrativa: "RA.28"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.155 RA.28 Jacarezinho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jardim.América
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.31"
          SameAs: "B.049"
          é.região.administrativa: "RA.31"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.049 RA.31 Jardim.América"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jardim.Botânico
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.028"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.028 RA.06 Jardim.Botânico"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jardim.Carioca
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.100"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.100 RA.20 Jardim.Carioca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jardim.Guanabara
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.099"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.099 RA.20 Jardim.Guanabara"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Jardim.Sulacap
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.32"
          SameAs: "B.137"
          é.região.administrativa: "RA.32"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.137 RA.32 Jardim.Sulacap"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Joá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.126"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.126 RA.24 Joá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Lagoa
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.027"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.027 RA.06 Lagoa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Lapa
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.02"
          SameAs: "B.161"
          é.região.administrativa: "RA.02"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.161 RA.02 Lapa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Laranjeiras
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.017"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.017 RA.04 Laranjeiras"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Leblon
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.026"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.026 RA.06 Leblon"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Leme
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.05"
          SameAs: "B.023"
          é.região.administrativa: "RA.05"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.023 RA.05 Leme"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Lins.de.Vasconcelos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.062"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.062 RA.13 Lins.de.Vasconcelos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Madureira
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.083"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.083 RA.15 Madureira"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Magalhães.Bastos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.32"
          SameAs: "B.138"
          é.região.administrativa: "RA.32"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.138 RA.32 Magalhães.Bastos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Mangueira
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.07"
          SameAs: "B.011"
          é.região.administrativa: "RA.07"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.011 RA.07 Mangueira"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Manguinhos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.10"
          SameAs: "B.039"
          é.região.administrativa: "RA.10"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.039 RA.10 Manguinhos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Maracanã
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.09"
          SameAs: "B.035"
          é.região.administrativa: "RA.09"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.035 RA.09 Maracanã"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Maré
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.30"
          SameAs: "B.157"
          é.região.administrativa: "RA.30"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.157 RA.30 Maré"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Marechal.Hermes
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.090"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.090 RA.15 Marechal.Hermes"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Maria.da.Graça
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.12"
          SameAs: "B.052"
          é.região.administrativa: "RA.12"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.052 RA.12 Maria.da.Graça"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Méier
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.063"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.063 RA.13 Méier"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Moneró
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.102"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.102 RA.20 Moneró"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Olaria
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.10"
          SameAs: "B.042"
          é.região.administrativa: "RA.10"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.042 RA.10 Olaria"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Osvaldo.Cruz
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.088"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.088 RA.15 Osvaldo.Cruz"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Paciência
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.19"
          SameAs: "B.148"
          é.região.administrativa: "RA.19"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.148 RA.19 Paciência"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Padre.Miguel
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.17"
          SameAs: "B.140"
          é.região.administrativa: "RA.17"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.140 RA.17 Padre.Miguel"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Paquetá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.21"
          SameAs: "B.013"
          é.região.administrativa: "RA.21"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.013 RA.21 Paquetá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Parada.de.Lucas
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.31"
          SameAs: "B.047"
          é.região.administrativa: "RA.31"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.047 RA.31 Parada.de.Lucas"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Parque.Anchieta
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.22"
          SameAs: "B.108"
          é.região.administrativa: "RA.22"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.108 RA.22 Parque.Anchieta"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Parque.Colúmbia
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.25"
          SameAs: "B.159"
          é.região.administrativa: "RA.25"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.159 RA.25 Parque.Colúmbia"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Pavuna
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.25"
          SameAs: "B.114"
          é.região.administrativa: "RA.25"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.114 RA.25 Pavuna"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Pechincha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.121"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.121 RA.16 Pechincha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Pedra.de.Guaratiba
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.26"
          SameAs: "B.153"
          é.região.administrativa: "RA.26"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.153 RA.26 Pedra.de.Guaratiba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Penha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.11"
          SameAs: "B.043"
          é.região.administrativa: "RA.11"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.043 RA.11 Penha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Penha.Circular
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.11"
          SameAs: "B.044"
          é.região.administrativa: "RA.11"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.044 RA.11 Penha.Circular"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Piedade
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.069"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.069 RA.13 Piedade"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Pilares
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.071"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.071 RA.13 Pilares"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Pitangueiras
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.094"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.094 RA.20 Pitangueiras"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Portuguesa
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.103"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.103 RA.20 Portuguesa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Praça.da.Bandeira
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.08"
          SameAs: "B.032"
          é.região.administrativa: "RA.08"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.032 RA.08 Praça.da.Bandeira"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Praça.Seca
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.124"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.124 RA.16 Praça.Seca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Praia.da.Bandeira
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.095"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.095 RA.20 Praia.da.Bandeira"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Quintino.Bocaiúva
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.079"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.079 RA.15 Quintino.Bocaiúva"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Ramos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.10"
          SameAs: "B.041"
          é.região.administrativa: "RA.10"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.041 RA.10 Ramos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Realengo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.32"
          SameAs: "B.139"
          é.região.administrativa: "RA.32"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.139 RA.32 Realengo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Recreio.dos.Bandeirantes
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.132"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.132 RA.24 Recreio.dos.Bandeirantes"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Riachuelo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.059"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.059 RA.13 Riachuelo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Ribeira
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.091"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.091 RA.20 Ribeira"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Ricardo.de.Albuquerque
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.22"
          SameAs: "B.109"
          é.região.administrativa: "RA.22"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.109 RA.22 Ricardo.de.Albuquerque"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Rio.Comprido
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.03"
          SameAs: "B.007"
          é.região.administrativa: "RA.03"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.007 RA.03 Rio.Comprido"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Rocha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.058"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.058 RA.13 Rocha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Rocha.Miranda
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.086"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.086 RA.15 Rocha.Miranda"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Rocinha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.27"
          SameAs: "B.154"
          é.região.administrativa: "RA.27"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.154 RA.27 Rocinha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Sampaio
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.060"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.060 RA.13 Sampaio"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Santa.Cruz
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.19"
          SameAs: "B.149"
          é.região.administrativa: "RA.19"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.149 RA.19 Santa.Cruz"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Santa.Teresa
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.23"
          SameAs: "B.014"
          é.região.administrativa: "RA.23"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.014 RA.23 Santa.Teresa"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Santíssimo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.18"
          SameAs: "B.143"
          é.região.administrativa: "RA.18"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.143 RA.18 Santíssimo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Santo.Cristo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.01"
          SameAs: "B.003"
          é.região.administrativa: "RA.01"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.003 RA.01 Santo.Cristo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: São.Conrado
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.031"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.031 RA.06 São.Conrado"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: São.Cristóvão
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.07"
          SameAs: "B.010"
          é.região.administrativa: "RA.07"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.010 RA.07 São.Cristóvão"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: São.Francisco.Xavier
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.057"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.057 RA.13 São.Francisco.Xavier"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Saúde
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.01"
          SameAs: "B.001"
          é.região.administrativa: "RA.01"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.001 RA.01 Saúde"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Senador.Camará
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.17"
          SameAs: "B.142"
          é.região.administrativa: "RA.17"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.142 RA.17 Senador.Camará"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Senador.Vasconcelos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.18"
          SameAs: "B.145"
          é.região.administrativa: "RA.18"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.145 RA.18 Senador.Vasconcelos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Sepetiba
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.19"
          SameAs: "B.150"
          é.região.administrativa: "RA.19"
          é.dentro.de: "Zona.Oeste"
          descrição: "Bairro N° B.150 RA.19 Sepetiba"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Tanque
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.123"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.123 RA.16 Tanque"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Taquara
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.122"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.122 RA.16 Taquara"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Tauá
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.101"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.101 RA.20 Tauá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Tijuca
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.08"
          SameAs: "B.033"
          é.região.administrativa: "RA.08"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.033 RA.08 Tijuca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Todos.os.Santos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.13"
          SameAs: "B.064"
          é.região.administrativa: "RA.13"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.064 RA.13 Todos.os.Santos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Tomás.Coelho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.12"
          SameAs: "B.056"
          é.região.administrativa: "RA.12"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.056 RA.12 Tomás.Coelho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Turiaçú
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.085"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.085 RA.15 Turiaçú"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Urca
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.04"
          SameAs: "B.022"
          é.região.administrativa: "RA.04"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.022 RA.04 Urca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vargem.Grande
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.131"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.131 RA.24 Vargem.Grande"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vargem.Pequena
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.24"
          SameAs: "B.130"
          é.região.administrativa: "RA.24"
          é.dentro.de: "Zona.Barra.da.Tijuca"
          descrição: "Bairro N° B.130 RA.24 Vargem.Pequena"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vasco.da.Gama
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.07"
          SameAs: "B.158"
          é.região.administrativa: "RA.07"
          é.dentro.de: "Zona.Centro"
          descrição: "Bairro N° B.158 RA.07 Vasco.da.Gama"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vaz.Lobo
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.15"
          SameAs: "B.084"
          é.região.administrativa: "RA.15"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.084 RA.15 Vaz.Lobo"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vicente.de.Carvalho
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.14"
          SameAs: "B.073"
          é.região.administrativa: "RA.14"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.073 RA.14 Vicente.de.Carvalho"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vidigal
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.06"
          SameAs: "B.030"
          é.região.administrativa: "RA.06"
          é.dentro.de: "Zona.Sul"
          descrição: "Bairro N° B.030 RA.06 Vidigal"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vigário.Geral
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.31"
          SameAs: "B.048"
          é.região.administrativa: "RA.31"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.048 RA.31 Vigário.Geral"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vila.da.Penha
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.14"
          SameAs: "B.074"
          é.região.administrativa: "RA.14"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.074 RA.14 Vila.da.Penha"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vila.Isabel
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.09"
          SameAs: "B.036"
          é.região.administrativa: "RA.09"
          é.dentro.de: "Zona.Grande.Tijuca"
          descrição: "Bairro N° B.036 RA.09 Vila.Isabel"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vila.Kennedy
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.17"
          SameAs: "B.162"
          é.região.administrativa: "RA.17"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.162 RA.17 Vila.Kennedy"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vila.Kosmos
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.14"
          SameAs: "B.072"
          é.região.administrativa: "RA.14"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.072 RA.14 Vila.Kosmos"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vila.Militar
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.32"
          SameAs: "B.135"
          é.região.administrativa: "RA.32"
          é.dentro.de: "Zona.Grande.Bangú"
          descrição: "Bairro N° B.135 RA.32 Vila.Militar"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vila.Valqueire
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.16"
          SameAs: "B.125"
          é.região.administrativa: "RA.16"
          é.dentro.de: "Zona.Jacarepaguá"
          descrição: "Bairro N° B.125 RA.16 Vila.Valqueire"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Vista.Alegre
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.14"
          SameAs: "B.075"
          é.região.administrativa: "RA.14"
          é.dentro.de: "Zona.Norte"
          descrição: "Bairro N° B.075 RA.14 Vista.Alegre"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Zumbi
        classe: Bairro
        Fatos:
          é.dentro.de: "RA.20"
          SameAs: "B.092"
          é.região.administrativa: "RA.20"
          é.dentro.de: "Zona.Ilhas"
          descrição: "Bairro N° B.092 RA.20 Zumbi"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Bairro"

    - Indivíduo:
        nome: Macrozona.01
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Estruturação Urbana"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: Macrozona.02
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Redução da Vulnerabilidade"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: Macrozona.03
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Desenvolvimento Estratégico"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: Macrozona.04
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Controle da Ocupação"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: Macrozona.05
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Requalificação Urbana"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: Macrozona.06
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Proteção Integral"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: Macrozona.07
        classe: Macrozona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Macrozona de Uso Sustentável"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Macrozona"

    - Indivíduo:
        nome: ZA
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Adensamento"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZCA1
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Conservação Ambiental"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZCA2
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Conservação Ambiental"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZCC
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Conservação Cultural"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZCS
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Conservação de Serviços"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZDM
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Desenvolvimento Misto"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZEI
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Expansão Industrial"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZEIS1
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Especial Interesse Social"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZEIS2
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Especial Interesse Social"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZEITE
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Especial de Interesse Turístico e Econômico"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZFU
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Faixa Urbana"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZOE
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de  Ocupação Especial"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZPP
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Proteção Paisagística"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZRM1
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Residencial Mista"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZRM2
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Residencial Mista"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZRM3
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Residencial Mista"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZRU1
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Residencial Unifamiliar"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZRU2
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Residencial Unifamiliar"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZUM
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Uso Misto"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: ZUPI
        classe: Zona.de.Uso
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona de Uso Predominantemente Industrial"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona.de.Uso"

    - Indivíduo:
        nome: Zona.Norte
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Norte"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Grande.Tijuca
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Grande Tijuca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Jacarepaguá
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Jacarepaguá"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Ilhas
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Ilhas"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Grande.Bangú
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Grande Bangú"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Barra.da.Tijuca
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Barra da Tijuca"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Oeste
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Oeste"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Centro
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Centro"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: Zona.Sul
        classe: Zona
        Fatos:
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Zona Sul"
          tema: "Cidade do Rio de Janeiro"
          subtema: "Zona"

    - Indivíduo:
        nome: EM.REBOC
        classe: Rebocador
        Fatos:
          descrição: "Embarcação tipo Rebocador."
          nome: "ReBoca"
          identificador.imo: "IMO 0000111"
          identificador.mmsi: "100000002"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Rebocador"

    - Indivíduo:
        nome: NAVIO.PETRO
        classe: Petroleiro
        Fatos:
          descrição: "Navio tipo petroleiro de médio porte."
          nome: "Petro-Medio"
          identificador.imo: "IMO 0000001"
          identificador.mmsi: "100000000"
          eslora: "180"
          calado: "10"
          manga: "15"
          tripulação.média: "20"
          dwt.mínimo: "25000"
          dwt.máximo: "45000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Petroleiro"

    - Indivíduo:
        nome: NAVIO.CARGA
        classe: Cargueiro
        Fatos:
          é.carregado.com: "CDryBox"
          descrição: "Navio tipo de cargas para navegação costeira."
          nome: "Costa-Carga"
          identificador.imo: "IMO 0000011"
          identificador.mmsi: "100000001"
          eslora: "100"
          calado: "7"
          manga: "15"
          tripulação.média: "20"
          dwt.mínimo: "5000"
          dwt.máximo: "10000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cargueiro"

    - Indivíduo:
        nome: NAVIO.HANDY
        classe: Handysize
        Fatos:
          descrição: "Navio tipo Handysize."
          nome: "Handy"
          identificador.imo: "IMO 0001111"
          identificador.mmsi: "100000003"
          eslora: "200"
          calado: "10"
          tripulação.média: "20"
          dwt.mínimo: "40000"
          dwt.máximo: "40000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Handysize"

    - Indivíduo:
        nome: NAVIO.HAMAX
        classe: Handymax
        Fatos:
          descrição: "Navio tipo Handymax."
          nome: "HanMax"
          identificador.imo: "IMO 0011111"
          identificador.mmsi: "100000004"
          eslora: "200"
          tripulação.média: "20"
          dwt.mínimo: "40000"
          dwt.máximo: "50000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Handymax"

    - Indivíduo:
        nome: NAVIO.SUPRA
        classe: Supramax
        Fatos:
          descrição: "Navio tipo Supramax."
          nome: "Maxim"
          identificador.imo: "IMO 0111111"
          identificador.mmsi: "100000005"
          eslora: "200"
          tripulação.média: "20"
          dwt.mínimo: "50000"
          dwt.máximo: "50000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Supramax"

    - Indivíduo:
        nome: NAVIO.PAMAX
        classe: Panamax
        Fatos:
          descrição: "Navio tipo Panamax."
          nome: "NaNamax."
          identificador.imo: "IMO 1111111"
          identificador.mmsi: "100000006"
          eslora: "294"
          calado: "12"
          manga: "32,3"
          tripulação.média: "25"
          dwt.mínimo: "50000"
          dwt.máximo: "80000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Panamax"

    - Indivíduo:
        nome: NAVIO.NEOPA
        classe: Neopanamax
        Fatos:
          descrição: "Navio tipo Neopanamax."
          nome: "NeoMax"
          identificador.imo: "IMO 2222222"
          identificador.mmsi: "100000007"
          eslora: "366"
          calado: "15,2"
          manga: "49"
          tripulação.média: "25"
          dwt.máximo: "120000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Neopanamax"

    - Indivíduo:
        nome: NAVIO.AFMAX
        classe: Aframax
        Fatos:
          descrição: "Navio tipo Aframax."
          nome: "Frica-Max"
          identificador.imo: "IMO 0222222"
          identificador.mmsi: "100000008"
          eslora: "250"
          calado: "16"
          manga: "44"
          tripulação.média: "30"
          dwt.mínimo: "80000"
          dwt.máximo: "120000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Aframax"

    - Indivíduo:
        nome: NAVIO.SUMAX
        classe: Suezmax
        Fatos:
          descrição: "Navio tipo Suezmax."
          nome: "SuMax."
          identificador.imo: "IMO 0022222"
          identificador.mmsi: "100000009"
          eslora: "275"
          calado: "68"
          manga: "50"
          tripulação.média: "30"
          dwt.mínimo: "120000"
          dwt.máximo: "200000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Suezmax"

    - Indivíduo:
        nome: NAVIO.CAPE
        classe: Capesize
        Fatos:
          descrição: "Navio tipo Capesize."
          nome: "PepeSiz"
          identificador.imo: "IMO 0002222"
          identificador.mmsi: "100000010"
          eslora: "290"
          calado: "18"
          manga: "45"
          tripulação.média: "35"
          dwt.mínimo: "150000"
          dwt.máximo: "220000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Capesize"

    - Indivíduo:
        nome: NAVIO.SUPER
        classe: Superpetroleiro
        Fatos:
          descrição: "Navio de carga de petróleo bruto para rotas intercontinentais, exigem portos especializados."
          nome: "China-01"
          identificador.imo: "IMO 0000222"
          identificador.mmsi: "100000011"
          eslora: "330"
          tripulação.média: "40"
          dwt.mínimo: "200000"
          dwt.máximo: "320000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Superpetroleiro"

    - Indivíduo:
        nome: NAVIO.ULTRA
        classe: Ultrapetroleiro
        Fatos:
          descrição: "Navio de carga de petróleo bruto usados em rotas entre Oriente Médio, Ásia e Europa, requerem terminais dedicados."
          nome: "SuP-01"
          identificador.imo: "IMO 0000022"
          identificador.mmsi: "100000012"
          eslora: "400"
          tripulação.média: "40"
          dwt.mínimo: "320000"
          dwt.máximo: "550000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Ultrapetroleiro"

    - Indivíduo:
        nome: NAVIO.CHINA
        classe: Chinamax
        Fatos:
          descrição: "Navio de carga de minério de ferro entre Brasil e China, exigem portos com infraestrutura específica."
          nome: "Ultra"
          identificador.imo: "IMO 0000002"
          identificador.mmsi: "100000013"
          eslora: "360"
          manga: "65"
          tripulação.média: "30"
          dwt.máximo: "400000"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Chinamax"

    - Indivíduo:
        nome: NAVIO.CruzeiroGeral
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico médio."
          nome: "DelMarTur"
          identificador.imo: "IMO 3333333"
          identificador.mmsi: "100000014"
          eslora: "350"
          calado: "10"
          manga: "55"
          tripulação: "2000"
          carga.de.passageiros: "6000"
          companhia: "Imaginária"
          um.insumo.de.propulsão: "Gás Natural Liquefeito (GNL) e células de combustível"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.ISeas
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "Icon of the Seas"
          identificador.imo: "IMO 9824146"
          eslora: "365"
          calado: "9,3"
          manga: "50"
          tripulação: "2350"
          carga.de.passageiros: "7600"
          companhia: "Royal Caribean"
          um.insumo.de.propulsão: "Gás Natural Liquefeito (GNL) e células de combustível"
          tonelagem.bruta: "250800"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.WSeas
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "Wonder of the Seas"
          identificador.imo: "IMO 9838345"
          identificador.mmsi: "311001033"
          eslora: "362"
          calado: "9,1"
          manga: "64"
          tripulação: "2204"
          carga.de.passageiros: "7000"
          companhia: "Royal Caribean"
          um.insumo.de.propulsão: "Diesel Marítimo de Baixo Teor de Enxofre (LSMGO Low Sulfur Marine Gas Oil)"
          tonelagem.bruta: "236857"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.MSCWE
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "MSC World Europa"
          identificador.imo: "IMO 9837420"
          eslora: "330"
          calado: "9"
          manga: "47"
          tripulação: "2100"
          carga.de.passageiros: "6762"
          companhia: "MSC Cruzeiros"
          um.insumo.de.propulsão: "Gás Natural Liquefeito (GNL)"
          tonelagem.bruta: "215863"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.OSeas
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "Oasis of the Seas"
          identificador.imo: "IMO 9383936"
          identificador.mmsi: "311020600"
          eslora: "360"
          calado: "9,3"
          manga: "65"
          tripulação: "2138"
          carga.de.passageiros: "6800"
          companhia: "Royal Caribean"
          um.insumo.de.propulsão: "Diesel Marítimo (LSMGO Low Sulfur Marine Gas Oil) e óleo combustível pesado (HFO – Heavy Fuel Oil)"
          tonelagem.bruta: "226838"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.QMary2
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "Queen Mary 2"
          identificador.imo: "IMO 9241061"
          identificador.mmsi: "310627000"
          eslora: "345"
          calado: "10,3"
          manga: "41"
          tripulação: "1173"
          carga.de.passageiros: "2691"
          companhia: "Cunard Line"
          um.insumo.de.propulsão: "Diesel Marítimo e Turbinas a Gás"
          tonelagem.bruta: "149215"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.NEpic
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "Norwegian Epic"
          identificador.imo: "IMO 9410569"
          identificador.mmsi: "311018500"
          eslora: "329"
          calado: "8,7"
          manga: "41"
          tripulação: "1724"
          carga.de.passageiros: "4100"
          companhia: "Norwegian Cruise Line"
          um.insumo.de.propulsão: "Diesel Marítimo (LSMGO Low Sulfur Marine Gas Oil) e óleo combustível pesado (HFO – Heavy Fuel Oil)"
          tonelagem.bruta: "155873"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: NAVIO.VikStar
        classe: Cruzeiro
        Fatos:
          descrição: "Navio tipo cruzeiro turístico."
          nome: "Viking Star"
          identificador.imo: "IMO 9650418"
          identificador.mmsi: "257903000"
          eslora: "227"
          manga: "28"
          tripulação: "465"
          carga.de.passageiros: "925"
          companhia: "Viking Ocean Cruises"
          um.insumo.de.propulsão: "Diesel-elétrico"
          tonelagem.bruta: "47800"
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicleVEHICLEMARINE]"
          tema: "Portos"
          subtema: "Cruzeiro"

    - Indivíduo:
        nome: CDryBox
        classe: Contenedor.de.Carga
        Fatos:
          descrição: "Conteiner de carga padrão de 20 pés."
          quem.fabricou: "DeckLog Transportes"
          comprimento: "6,06"
          largura: "2,44"
          altura: "2,59"
          tema: "Portos"
          subtema: "Contenedor.de.Carga"

    - Indivíduo:
        nome: C40PES
        classe: Contenedor.de.Carga
        Fatos:
          descrição: "Conteiner de carga padrão de 40 pés."
          quem.fabricou: "DeckLog Transportes"
          comprimento: "12,19"
          largura: "2,44"
          altura: "2,59"
          tema: "Portos"
          subtema: "Contenedor.de.Carga"

    - Indivíduo:
        nome: CHCube40
        classe: Contenedor.de.Carga
        Fatos:
          descrição: "Conteiner de carga de 40 pés alto."
          quem.fabricou: "DeckLog Transportes"
          comprimento: "12,19"
          largura: "2,44"
          altura: "2,89"
          tema: "Portos"
          subtema: "Contenedor.de.Carga"

    - Indivíduo:
        nome: CHCube45
        classe: Contenedor.de.Carga
        Fatos:
          descrição: "Conteiner de carga de 45 pés alto."
          quem.fabricou: "DeckLog Transportes"
          comprimento: "13,72"
          largura: "2,44"
          altura: "2,89"
          tema: "Portos"
          subtema: "Contenedor.de.Carga"

    - Indivíduo:
        nome: Reefer20
        classe: Contenedor.de.Carga
        Fatos:
          descrição: "Conteiner refrigerado de 20 pés."
          quem.fabricou: "DeckLog Transportes"
          comprimento.interno: "5,45"
          largura.interna: "2,29"
          altura.interna: "2,26"
          tema: "Portos"
          subtema: "Contenedor.de.Carga"

    - Indivíduo:
        nome: Reefer40
        classe: Contenedor.de.Carga
        Fatos:
          descrição: "Conteiner refrigerado de 40 pés."
          quem.fabricou: "DeckLog Transportes"
          comprimento.interno: "11,58"
          largura.interna: "2,29"
          altura.interna: "2,26"
          tema: "Portos"
          subtema: "Contenedor.de.Carga"

    - Indivíduo:
        nome: PORTO.RIO
        classe: Porto.Marítimo
        Fatos:
          é.habilitação.para: "NAVIO.ULTRA"
          descrição: "Representa um elemento que define todo o Porto de Rio de Janeiro."
          nome: "Porto do Rio de Janeiro"
          latitude: "-22,891934"
          longitude: "-43,19528"
          quantidade.de.berços: "29"
          profundidade: "15"
          cais.acostável: "6800"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarineFacilityPORT ]"
          tema: "Portos"
          subtema: "Porto.Marítimo"

    - Indivíduo:
        nome: CAISRIO
        classe: Cais
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Representa um elemento que define o Cais do Porto de Rio de Janeiro."
          nome: "Cais do Porto do Rio de Janeiro"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarineFacilityQUAY ]"
          tema: "Portos"
          subtema: "Cais"

    - Indivíduo:
        nome: PIERMAUA
        classe: Pier
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Representa um elemento que define o Pier do Porto de Rio de Janeiro na região da Praça Mauá."
          nome: "Pier da Praça Mauá"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarineFacilityJETTY ]"
          tema: "Portos"
          subtema: "Pier"

    - Indivíduo:
        nome: FAR.IRASA
        classe: Farol
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Representa um elemento que define o farol (Lighthouse) de acesso à Baia de Guanabara em Rio de Janeiro."
          nome: "Farol da Ilha Rasa"
          latitude: "-23,063933"
          longitude: "-43,145844"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcNavigationElementBEACON ]"
          tema: "Portos"
          subtema: "Farol"

    - Indivíduo:
        nome: ARMAZEN.1
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 1 do Porto do Rio de Janeiro."
          nome: "Armazen 1"
          para.arrendamento: "Arrendamento"
          quem.opera: "Píer Mauá"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: ARMAZEN.2
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 2 do Porto do Rio de Janeiro."
          nome: "Armazen 2"
          para.arrendamento: "Arrendamento"
          quem.opera: "Píer Mauá"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: ARMAZEN.3
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 3 do Porto do Rio de Janeiro."
          nome: "Armazen 3"
          para.arrendamento: "Arrendamento"
          quem.opera: "Píer Mauá"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: ARMAZEN.4
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 4 do Porto do Rio de Janeiro."
          nome: "Armazen 4"
          para.arrendamento: "Arrendamento"
          quem.opera: "Píer Mauá"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: ARMAZEN.5
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 5 do Porto do Rio de Janeiro."
          nome: "Armazen 5"
          para.arrendamento: "TPU"
          quem.opera: "Píer Mauá"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: ARMAZEN.6
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 6 do Porto do Rio de Janeiro."
          nome: "Armazen 6"
          para.arrendamento: "Cessão de Uso "
          quem.opera: "Prefeitura"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: ARMAZEN.7
        classe: Zona.de.Estocagem
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Armazen n° 7 do Porto do Rio de Janeiro."
          nome: "Armazen 7"
          para.arrendamento: "Público"
          quem.opera: "CDRJ"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Estocagem"

    - Indivíduo:
        nome: PATIO.6
        classe: Zona.de.Pátio
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Patio n° 6-7 do Porto do Rio de Janeiro."
          nome: "Pátio 6-7"
          para.arrendamento: "Público"
          quem.opera: "CDRJ"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Pátio"

    - Indivíduo:
        nome: PATIO.7
        classe: Zona.de.Pátio
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Patio n°7-8 do Porto do Rio de Janeiro."
          nome: "Pátio 7-8"
          para.arrendamento: "Público"
          quem.opera: "CDRJ"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcMarinePartSTORAGEAREA ]"
          tema: "Portos"
          subtema: "Zona.de.Pátio"

    - Indivíduo:
        nome: NRORD.2620
        classe: Bóia.de.Navegação
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Boia de inicio do Canal de Aproximação ao Porto do Rio de Janeiro."
          nome: "NRORD.2620"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcNavigationElementBUOY ]"
          tema: "Portos"
          subtema: "Bóia.de.Navegação"

    - Indivíduo:
        nome: NRORD.2616
        classe: Bóia.de.Navegação
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Boia de inicio do Canal de Aproximação ao Porto do Rio de Janeiro."
          nome: "NRORD.2616"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcNavigationElementBUOY ]"
          tema: "Portos"
          subtema: "Bóia.de.Navegação"

    - Indivíduo:
        nome: NRORD.2654
        classe: Bóia.de.Navegação
        Fatos:
          é.pertencente.a: "PORTO.RIO"
          descrição: "Boia de bifurcação de canal preferencial a boreste (VEV)."
          nome: "NRORD.2654"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcNavigationElementBUOY ]"
          tema: "Portos"
          subtema: "Bóia.de.Navegação"

    - Indivíduo:
        nome: Sandero
        classe: Automóvel
        Fatos:
          descrição: "Carro da Reanult modelo Sandero."
          categoria.revit: "[ OST_Entourage ]"
          classe.ifc: "[ IfcVehicle ]"
          tema: "Portos"
          subtema: "Automóvel"

---
