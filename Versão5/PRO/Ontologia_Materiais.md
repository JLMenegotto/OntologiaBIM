---
type: Materiais
título: Arquivo de consulta do tema Materiais
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:18:32
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:03:54"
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

    - Classe: Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Carbono"
        es: "Carbono"
        en: "Carbon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.01 ]"

    - Classe: Silício
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Silício"
        es: "Silicio"
        en: "Silicon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.03 ]"

    - Classe: Fósforo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Fósforo"
        es: "Fósforo"
        en: "Phosphorus"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.05 ]"

    - Classe: Enxofre
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Enxofre"
        es: "Sulfuro"
        en: "Sulfur"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.07 ]"

    - Classe: Cálcio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Cálcio"
        es: "Calcio"
        en: "Calcium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.09 ]"

    - Classe: Iodo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Iodo"
        es: "Yodo"
        en: "Iodine"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.11 ]"

    - Classe: Boro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Boro"
        es: "Boro"
        en: "Boron"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.13 ]"

    - Classe: Magnêsio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Magnêsio"
        es: "Magnesius"
        en: "Magnesius"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.15 ]"

    - Classe: Aluminio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Aluminio"
        es: "Aluminio"
        en: "Aluminum"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.17 ]"

    - Classe: Potássio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Potássio"
        es: "Potasio"
        en: "Potassium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.19 ]"

    - Classe: Titânio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Titânio"
        es: "Titanio"
        en: "Titanium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.21 ]"

    - Classe: Vanádio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Vanádio"
        es: "Vanadio"
        en: "Vanadium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.23 ]"

    - Classe: Crômio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Crômio"
        es: "Cromo"
        en: "Chromium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.25 ]"

    - Classe: Manganês
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Manganês"
        es: "Manganeso"
        en: "Manganese"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.27 ]"

    - Classe: Feno
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Feno"
        es: "Heno"
        en: "Hay"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.29 ]"

    - Classe: Cobalto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Cobalto"
        es: "Cobalto"
        en: "Cobalt"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.31 ]"

    - Classe: Níquel
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Níquel"
        es: "Níquel"
        en: "Nickel"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.33 ]"

    - Classe: Cobre.Q
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Cobre"
        es: "Cobre"
        en: "Copper"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.35 ]"

    - Classe: Zinco
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Zinco"
        es: "Zinc"
        en: "Zinc"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.37 ]"

    - Classe: Arsênico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Arsênico"
        es: "Arsénico"
        en: "Arsenic"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.39 ]"

    - Classe: Molibdênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Molibdênio"
        es: "Molibdeno"
        en: "Molybdenum"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.41 ]"

    - Classe: Prata
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Prata"
        es: "Plata"
        en: "Silver"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.43 ]"

    - Classe: Cádmio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Cádmio"
        es: "Cadmio"
        en: "Cadmium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.45 ]"

    - Classe: Estanho
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Estanho"
        es: "Estaño"
        en: "Tin"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.47 ]"

    - Classe: Antimônio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Antimônio"
        es: "Antimonio"
        en: "Antimony"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.49 ]"

    - Classe: Tungstênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Tungstênio"
        es: "Tungsteno"
        en: "Tungsten"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.51 ]"

    - Classe: Ouro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Ouro"
        es: "Oro"
        en: "Gold"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.53 ]"

    - Classe: Chumbo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Chumbo"
        es: "Plomo"
        en: "Lead"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.55 ]"

    - Classe: Bismuto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Sólido
      Definição:
        pt: "Bismuto"
        es: "Bismuto"
        en: "Bismuth"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.10.57 ]"

    - Classe: Mercúrio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Liquido
      Definição:
        pt: "Mercúrio"
        es: "Mercurio"
        en: "Mercury"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.30.01 ]"

    - Classe: Hidrogênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Hidrogênio"
        es: "Hidrógeno"
        en: "Hydrogen"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.01 ]"

    - Classe: Hélio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Hélio"
        es: "Helio"
        en: "Helium"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.03 ]"

    - Classe: Nitrogênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Nitrogênio"
        es: "Nitrógeno"
        en: "Nitrogen"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.05 ]"

    - Classe: Oxigênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Oxigênio"
        es: "Oxígeno"
        en: "Oxygen"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.07 ]"

    - Classe: Flúor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Flúor"
        es: "Flúor"
        en: "Fluoride"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.09 ]"

    - Classe: Neônio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Neônio"
        es: "Neón"
        en: "Neon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.11 ]"

    - Classe: Cloro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Cloro"
        es: "Cloro"
        en: "Chlorine"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.13 ]"

    - Classe: Argônio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Argônio"
        es: "Argón"
        en: "Argon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.15 ]"

    - Classe: Criptônio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Criptônio"
        es: "Krypton"
        en: "Krypton"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.17 ]"

    - Classe: Xenônio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Xenônio"
        es: "Xenón"
        en: "Xenon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.19 ]"

    - Classe: Radônio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Elementos.Químicos
        Niv4: Elemento.Químico.Gasoso
      Definição:
        pt: "Radônio"
        es: "Radón"
        en: "Radon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.10.40.21 ]"

    - Classe: Lá
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Animais
        Niv4: Matéria.Animal
      Definição:
        pt: "Lã"
        es: "Lana"
        en: "Wool"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.50.01.01.01 ]"

    - Classe: Crina
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Animais
        Niv4: Matéria.Animal
      Definição:
        pt: "Crina"
        es: "Crina"
        en: "Mane"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.50.01.01.02 ]"

    - Classe: Couro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Animais
        Niv4: Matéria.Animal
      Definição:
        pt: "Couro"
        es: "Cuero"
        en: "Leather"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.50.01.03.01 ]"

    - Classe: Sebo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Animais
        Niv4: Matéria.Animal
      Definição:
        pt: "Sebo"
        es: "Sebo"
        en: "Tallow"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.50.01.03.02 ]"

    - Classe: Borracha.DPNR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural desproteinada"
        es: "Caucho natural desproteicado"
        en: "Deproteinated natural rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.LNR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural líquida"
        es: "Caucho natural líquido"
        en: "Liquid Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.SP
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural de processamento superior"
        es: "Caucho natural de procesamiento superior"
        en: "Superior processing natural rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.CV
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural de viscosidade controlada"
        es: "Caucho natural con viscosidad controlada"
        en: "Controlled viscosity natural rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.ENR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural epoxidada"
        es: "Caucho natural epooxidado"
        en: "Epoxidized Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.MGNR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural enxertada com metacrilato"
        es: "Caucho natural injertado con metacrilato"
        en: "Natural rubber grafted with methacrylate"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.OENR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural estendida com óleo"
        es: "Caucho natural extendido con aceite"
        en: "Natural rubber extended with oil"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.TPNR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Derivadas
      Definição:
        pt: "Borracha natural termoplástica"
        es: "Caucho natural termoplástico"
        en: "Thermoplastic natural rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha"
        es: "Goma"
        en: "Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.Butilica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha Butilica"
        es: "Caucho butílico"
        en: "Butyl Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09.01 ]"

    - Classe: Neoprene
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Neoprene"
        es: "Neopreno"
        en: "Neoprene"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09.02 ]"

    - Classe: Silicone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Silicone"
        es: "Silicona"
        en: "Silicone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09.03 ]"

    - Classe: Polisulfato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Polisulfato"
        es: "Polisulfato"
        en: "Polysulfate"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09.04 ]"

    - Classe: Borracha.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha Natural"
        es: "Caucho natural"
        en: "Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.Látex
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Seiva extraída da seringueira (Hevea brasiliensis), base da borracha natural"
        es: "Savia extraída del árbol de caucho (Hevea brasiliensis), la base del caucho natural"
        en: "Sap extracted from the rubber tree (Hevea brasiliensis), the basis of natural rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.Folha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Folhas fumadas de borracha natural"
        es: "Láminas ahumadas con caucho natural"
        en: "Natural rubber smoked sheets"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.Crepe
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha natural em forma de lâminas finas (crepe pálido, castanho, etc.)"
        es: "Goma natural en forma de hojas finas (crepé claro, marrón, etc.)"
        en: "Natural rubber in the form of thin blades (pale crepe, brown, etc.)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.ADS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Folhas secas ao ar"
        es: "Hojas secas al aire"
        en: "Air dried leaves"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.SMR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha natural padrão da Malásia"
        es: "Caucho Natural Estándar de Malasia"
        en: "Malaysian Standard Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.SIR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha natural padrão da Indonésia"
        es: "Caucho Natural Estándar de Indonesia"
        en: "Indonesia Standard Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.STR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha natural padrão da Tailândia"
        es: "Caucho Natural Estándar de Tailandia"
        en: "Thailand Standard Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.SR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha natural padrão genérica"
        es: "Goma Natural Genérica Estándar"
        en: "Generic Standard Natural Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.SVR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Borrachas.Naturais
      Definição:
        pt: "Borracha natural padrão do Vietnã"
        es: "Caucho natural estándar de Vietnam"
        en: "Vietnam standard natural rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.SBR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Sintéticas
      Definição:
        pt: "Borracha sintética de estireno-butadieno (pneus)"
        es: "Caucho sintético estireno-butadiena (neumáticos)"
        en: "Styrene-butadiene synthetic rubber (tires)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.NBR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Sintéticas
      Definição:
        pt: "Borracha sintética de acrilonitrila-butadieno (resistente a óleos)"
        es: "Caucho sintético acrilonitrilo-butadieno (resistente al aceite)"
        en: "Acrylonitrile-butadiene synthetic rubber (oil resistant)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.EPDM
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Sintéticas
      Definição:
        pt: "Borracha sintética de etileno-propileno-dieno (resistente ao ozônio)"
        es: "Caucho sintético etileno-propileno-dieno (resistente al ozono)"
        en: "Ethylene-propylene-diene synthetic rubber (ozone resistant)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.PU
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Sintéticas
      Definição:
        pt: "Poliuretano com alta resistência à abrasão"
        es: "Poliuretano con alta resistencia a la abrasion"
        en: "Polyurethane with high abrasion resistance"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09 ]"

    - Classe: Borracha.IIR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Sintéticas
      Definição:
        pt: "Borracha sintética butílica impermeável"
        es: "Caucho sintético butílica impermeable"
        en: "Waterproof Butyl Synthetic Rubber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09.01 ]"

    - Classe: Borracha.CR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Elásticas
        Niv4: Borrachas.Sintéticas
      Definição:
        pt: "Borracha sintética de cloropreno (Neoprene)"
        es: "Caucho sintético de cloropreno (neopreno)"
        en: "Synthetic Chloroprene Rubber (Neoprene)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.09.02 ]"

    - Classe: Tijolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Vermelhas
      Definição:
        pt: "Tijolo"
        es: "Ladrillo"
        en: "Brick"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Telha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Vermelhas
      Definição:
        pt: "Telha"
        es: "Azulejos"
        en: "Tile"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Bloco.Cerâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Vermelhas
      Definição:
        pt: "Bloco Cerâmico"
        es: "Bloque cerámico"
        en: "Ceramic Block"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Tubo.Cerâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Vermelhas
      Definição:
        pt: "Tubo Cerâmico"
        es: "Tubo cerámico"
        en: "Ceramic Tube"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.de.Porcelana
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Brancas
      Definição:
        pt: "Peça de Porcelana"
        es: "Pieza de porcelana"
        en: "Porcelain Piece"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09.07 ]"

    - Classe: Peça.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Brancas
      Definição:
        pt: "Peça Sanitária"
        es: "Parte sanitaria"
        en: "Sanitary Part"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09.09 ]"

    - Classe: Peça.Acabamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Brancas
      Definição:
        pt: "Peça Acabamento"
        es: "Parte de Finalización"
        en: "Finishing Part"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.Revestimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Brancas
      Definição:
        pt: "Peça Revestimento"
        es: "Recubrimiento de piezas"
        en: "Piece Coating"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.Decorativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Brancas
      Definição:
        pt: "Peça Decorativa"
        es: "Pieza decorativa"
        en: "Decorative Piece"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.Refratária
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Grises
      Definição:
        pt: "Peça Refratária"
        es: "Parte refractaria"
        en: "Refractory Part"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.Isolante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Grises
      Definição:
        pt: "Peça Isolante"
        es: "Parte aislante"
        en: "Insulating Part"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.Eletrônica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Grises
      Definição:
        pt: "Peça Eletrônica"
        es: "Parte electrónica"
        en: "Electronic Part"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Peça.Biomédica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Cerâmicas
        Niv4: Cerâmicas.Grises
      Definição:
        pt: "Peça Biomédica"
        es: "Parte biomédica"
        en: "Biomedical Part"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Hidrocarboneto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Hidrocarboneto"
        es: "Hidrocarburos"
        en: "Hydrocarbon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.20 ]"

    - Classe: Gas.Propano
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Propano"
        es: "Propano"
        en: "Propane"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.20.01 ]"

    - Classe: Gas.Butano
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Gas.Butano"
        es: "Gas Butano"
        en: "Butane Gas"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.20.03 ]"

    - Classe: Gas.GLP
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "GLP"
        es: "GLP"
        en: "LPG"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.20.05 ]"

    - Classe: Gas.Refrigerante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Gas.Refrigerante"
        es: "Gas. Refrigerante"
        en: "Gas.Refrigerant"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30 ]"

    - Classe: Fluorocarbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Fluorocarbono"
        es: "Fluorocarbono"
        en: "Fluorocarbon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01 ]"

    - Classe: CFC-11
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Triclorofluorometano (CFC-11)"
        es: "Triclorofluorometano (CFC-11)"
        en: "Trichlorofluoromethane (CFC-11)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.01 ]"

    - Classe: CFC-12
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Diclorodifluorometano (CFC-12)"
        es: "Diclorodifluorometano (CFC-12)"
        en: "Dichlorodifluoromethane (CFC-12)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.02 ]"

    - Classe: CFC-13
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Clorotrifluorometano (CFC-13)"
        es: "Clorotrifluorometano (CFC-13)"
        en: "Chlorotrifluoromethane (CFC-13)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.03 ]"

    - Classe: HCFC-22
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Clorodifluorometano (HCFC-22)"
        es: "Clorodifluorometano (HCFC-22)"
        en: "Chlorodifluoromethane (HCFC-22)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.04 ]"

    - Classe: HFC-23
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Trifluorometano (HFC-23)"
        es: "Trifluorometano (HFC-23)"
        en: "Trifluoromethane (HFC-23)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.05 ]"

    - Classe: CFC-113
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Triclorotrifluoretano (CFC-113)"
        es: "Triclorotrifluoroetano (CFC-113)"
        en: "Trichlorotrifluoroethane (CFC-113)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.06 ]"

    - Classe: CFC-114
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Diclorotetrafluoretano (CFC-114)"
        es: "Diclorotetrafluoroetano (CFC-114)"
        en: "Dichlorotetrafluoroethane (CFC-114)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.07 ]"

    - Classe: CFC-115
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Cloropentafluoretano (CFC-115)"
        es: "Cloropentafluoroetano (CFC-115)"
        en: "Chloropentafluoroethane (CFC-115)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.08 ]"

    - Classe: CFC-116
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Hexafluoroetano (CFC-116)"
        es: "Hexafluoroetano (CFC-116)"
        en: "Hexafluoroethane (CFC-116)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.09 ]"

    - Classe: HFC-134a
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Tetrafluoroetano (HFC-134a)"
        es: "Tetrafluoroetano (HFC-134a)"
        en: "Tetrafluoroethane (HFC-134a)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.10 ]"

    - Classe: HFC-227ea
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Heptafluoropropano (HFC-227ea)"
        es: "Heptafluoropropano (HFC-227ea)"
        en: "Heptafluoropropane (HFC-227ea)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.30.01.11 ]"

    - Classe: Halon
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Gas Halon"
        es: "Halón de gas"
        en: "Gas Halon"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.40.01 ]"

    - Classe: Halon1211
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Bromoclorodifluorometano (Halon 1211)"
        es: "Bromoclorodifluorometano (Halón 1211)"
        en: "Bromochlorodifluoromethane (Halon 1211)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.40.01.01 ]"

    - Classe: Halon1301
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Bromotrifluorometano (Halon 1301)"
        es: "Bromotrifluorometano (Halón 1301)"
        en: "Bromotrifluoromethane (Halon 1301)"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.40.01.02 ]"

    - Classe: Ar.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Ar Natural"
        es: "Aire natural"
        en: "Natural Air"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.10.01 ]"

    - Classe: Dióxido.de.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Dióxido de Carbono"
        es: "Dióxido de carbono"
        en: "Carbon Dioxide"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.10.03 ]"

    - Classe: Monóxido.de.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Monóxido de Carbono"
        es: "Monóxido de carbono"
        en: "Carbon Monoxide"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.10.05 ]"

    - Classe: Vapor.de.Água
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Gasosas
        Niv4: Gases
      Definição:
        pt: "Vapor de Água"
        es: "Vapor de agua"
        en: "Water Vapor"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.40.10.07 ]"

    - Classe: Seda
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.de.Insetos
        Niv4: Matéria.Inseto
      Definição:
        pt: "Seda"
        es: "Seda"
        en: "Silk"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.50.03.01 ]"

    - Classe: Cera.de.Abelha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.de.Insetos
        Niv4: Matéria.Inseto
      Definição:
        pt: "Cera de Abelha"
        es: "Cera de abeja"
        en: "Beeswax"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.50.03.02 ]"

    - Classe: Água.Doce
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água Doce"
        es: "Agua dulce"
        en: "Fresh Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01 ]"

    - Classe: Água.da.Chuva
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água da Chuva"
        es: "Agua de lluvia"
        en: "Rainwater"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01.01 ]"

    - Classe: Água.Mineral
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água Mineral"
        es: "Agua mineral"
        en: "Mineral Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01.02 ]"

    - Classe: Água.Destilada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água Destilada"
        es: "Agua destilada"
        en: "Distilled Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01.03 ]"

    - Classe: Água.Deionizada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água Deionizada"
        es: "Agua desionizada"
        en: "Deionized Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01.04 ]"

    - Classe: Água.Dura
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água Dura"
        es: "Agua dura"
        en: "Hard Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01.05 ]"

    - Classe: Água.de.Reuso
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água de Reuso"
        es: "Reutilizar agua"
        en: "Reuse Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.01.06 ]"

    - Classe: Água.Salgada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água Salgada"
        es: "Agua salada"
        en: "Salt Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.03 ]"

    - Classe: Água.do.Mar
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Águas
      Definição:
        pt: "Água do Mar"
        es: "Agua de Mar"
        en: "Sea Water"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.10.03.01 ]"

    - Classe: Líquido.Vegetal
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Líquido Vegetal"
        es: "Líquido vegetal"
        en: "Vegetable Liquid"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.40 ]"

    - Classe: Oleo.Vegetal
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Oleo Vegetal"
        es: "Aceite vegetal"
        en: "Vegetable Oil"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.40.01 ]"

    - Classe: Líquido.Animal
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Líquido Animal"
        es: "Líquido animal"
        en: "Animal Liquid"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.50 ]"

    - Classe: Oleo.de.Peixe
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Oleo de Peixe"
        es: "Aceite de pescado"
        en: "Fish Oil"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.50.01 ]"

    - Classe: Solução.Base.Água
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Solução Base Água"
        es: "Solución a base de agua"
        en: "Water-Based Solution"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.20 ]"

    - Classe: Solução.Ácida
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Solução Ácida"
        es: "Solución ácida"
        en: "Acid Solution"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.20.01 ]"

    - Classe: Solução.Alcalina
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Solução Alcalina"
        es: "Solución alcalina"
        en: "Alkaline Solution"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.20.03 ]"

    - Classe: Solução.a.Base.de.Água
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Solução a Base de Água"
        es: "Solución a base de agua"
        en: "Water-Based Solution"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.20.05 ]"

    - Classe: Alcóol
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Alcóol"
        es: "Alcohol"
        en: "Alcohol"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.60.01 ]"

    - Classe: Lubrificante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Lubrificante"
        es: "Lubricante"
        en: "Lubricant"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.60.03 ]"

    - Classe: Amonia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Líquidas
        Niv4: Líquidos.Soluções
      Definição:
        pt: "Amonia"
        es: "Amoníaco"
        en: "Ammonia"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.60.05 ]"

    - Classe: Aço.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Aço Carbono"
        es: "Acero al carbono"
        en: "Carbon Steel"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.01 ]"

    - Classe: Aço.Inox
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Aço Inox"
        es: "Acero inoxidable"
        en: "Stainless Steel"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.03 ]"

    - Classe: Aço.Liga
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Aço Liga"
        es: "Acero aleado"
        en: "Alloy Steel"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.05 ]"

    - Classe: Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Alumínio"
        es: "Aluminio"
        en: "Aluminum"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.03 ]"

    - Classe: Bronze
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Bronzes"
        es: "Bronces"
        en: "Bronzes"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05.03 ]"

    - Classe: Cobre
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Cobres"
        es: "Cobres"
        en: "Coppers"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05 ]"

    - Classe: Ferro.Fundido
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Ferro Fundido"
        es: "Hierro fundido"
        en: "Cast Iron"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.01 ]"

    - Classe: Ferro.Forjado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Ferro Forjado"
        es: "Hierro Forjado"
        en: "Wrought Iron"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.02 ]"

    - Classe: Ferro.Fundido.Dúctil
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Ferro Fundido Dúctil"
        es: "Hierro fundido dúctil"
        en: "Ductile Cast Iron"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Classe: Ferro.Fundido.Nodular
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Ferro Fundido Nodular"
        es: "Hierro fundido nodular"
        en: "Nodular Cast Iron"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Classe: Ferro.Maleável
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Ferro Maleável"
        es: "Hierro maleable"
        en: "Malleable Iron"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.04 ]"

    - Classe: Latão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais
      Definição:
        pt: "Latões"
        es: "Metales"
        en: "Brass"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05.01 ]"

    - Classe: Zincado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Zinco"
        es: "Zinc"
        en: "Zinc"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.07 ]"

    - Classe: Liga.Zinco
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Liga Zinco"
        es: "Aleación de zinc"
        en: "Zinc Alloy"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.07 ]"

    - Classe: Liga.Zinco.Chumbo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Liga Zinco Chumbo"
        es: "Aleación de zinc y plomo"
        en: "Zinc Lead Alloy"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.07.01 ]"

    - Classe: Zamac
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Zamac"
        es: "Zamac"
        en: "Zamac"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.07.01.01 ]"

    - Classe: Mazac
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Mazac"
        es: "Mazac"
        en: "Mazac"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.07.03.01 ]"

    - Classe: Liga.Chumbo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Liga Chumbo"
        es: "Aleación de plomo"
        en: "Lead Alloy"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.09 ]"

    - Classe: Liga.Chumbo.Estanho
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Liga Chumbo Estanho"
        es: "Aleación de plomo-estaño"
        en: "Lead-Tin Alloy"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.09.01 ]"

    - Classe: Teme
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Metálicas
        Niv4: Metais.Ligas
      Definição:
        pt: "Teme"
        es: "Teme"
        en: "Teme"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.20.09.01.01 ]"

    - Classe: Solos
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Solos"
        es: "Suelos"
        en: "Soils"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.01 ]"

    - Classe: Silicato.de.Cálcio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Silicato de Cálcio"
        es: "Silicato de calcio"
        en: "Calcium Silicate"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.09 ]"

    - Classe: Magnésia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Magnésia"
        es: "Magnesia"
        en: "Magnesia"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.11 ]"

    - Classe: Areia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Areia"
        es: "Arena"
        en: "Sand"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.50.05 ]"

    - Classe: Crisotila
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Crisotila"
        es: "Crisotile"
        en: "Chrysotile"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.09.01 ]"

    - Classe: Grafite
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Grafite"
        es: "Grafito"
        en: "Graphite"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.09.03 ]"

    - Classe: Preto.de.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Preto de Carbono"
        es: "Negro de carbón"
        en: "Carbon Black"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.09.05 ]"

    - Classe: Cloreto.de.Sódio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Cloreto de Sódio"
        es: "Cloruro de sodio"
        en: "Sodium Chloride"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.09.07 ]"

    - Classe: Quartzo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Complementa aumentando a resistência mecânica e térmica."
        es: "Complementa aumentando la resistencia mecánica y térmica."
        en: "Complements by increasing mechanical and thermal resistance."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.50.01 ]"

    - Classe: Feldspato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Complementa atuando como fundente, reduz a temperatura de fusão."
        es: "Complementa su función de fundente, reduce la temperatura de fusión."
        en: "It complements acting as a flux, reduces the melting temperature."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Carbonato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Complementa controlando a retração e estabilidade."
        es: "Complementa controlando la contracción y la estabilidad."
        en: "Complements by controlling shrinkage and stability."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Óxido.Metálico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Complementa influenciando a cor e outras propriedades."
        es: "Complementa influyendo en el color y otras propiedades."
        en: "It complements by influencing color and other properties."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cinza.Mineral
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Cinza Mineral"
        es: "Ceniza mineral"
        en: "Mineral Ash"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.11.03.01 ]"

    - Classe: Fibra.de.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Fibra de Carbono"
        es: "Fibra de carbono"
        en: "Carbon Fiber"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.11.03.02 ]"

    - Classe: Carboneto.de.Silício
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Carboneto de Silício"
        es: "Carburo de silicio"
        en: "Silicon Carbide"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.11.03.03 ]"

    - Classe: Cermet
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais
        Niv4: Agregados
      Definição:
        pt: "Cermet"
        es: "Cermet"
        en: "Cermet"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.11.03.04 ]"

    - Classe: Granito
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Originada em rocha magmática intrusiva formada pelo resfriamento lento do magma. Composta por Quartzo, mica e feldspato. Muito dura, resistente, cores variadas (cinza, rosa, preto)Usada em bancadas, pisos, revestimentos, fachadas e monumentos."
        es: "Se originó en roca magmática intrusiva formada por el lento enfriamiento del magma. Compuesto por cuarzo, mica y feldespato. Muy duro, resistente, de colores variados (gris, rosa, negro). Se usa en encimeras, suelos, recubrimientos, fachadas y monumentos."
        en: "It originated in intrusive magmatic rock formed by the slow cooling of magma. Composed of Quartz, mica and feldspar. Very hard, resistant, varied colors (gray, pink, black)Used in countertops, floors, coatings, facades and monuments."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.01 ]"

    - Classe: Mármore
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Originada em calcários submetidos a altas pressões e temperaturas. Composto principalmente por calcita. Textura cristalina, veios decorativos, mais poroso que o granito. Usada em bancadas, pisos, revestimentos."
        es: "Se originó en calizas sometidas a altas presiones y temperaturas. Compuesto principalmente de calcita. Textura cristalina, vetas decorativas, más porosas que el granito. Se usa en encimeras, suelos, recubrimientos."
        en: "Originated in limestones subjected to high pressures and temperatures. Composed mainly of calcite. Crystalline texture, decorative veins, more porous than granite. Used in countertops, floors, coatings."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.03 ]"

    - Classe: Pedra.Luminária
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Luminária"
        es: "Lámpara Piedra"
        en: "Lamp Stone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.05 ]"

    - Classe: Pedra.Mineira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Mineira"
        es: "Pedra Mineira"
        en: "Pedra Mineira"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.07 ]"

    - Classe: Pedra.Goiás
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Goiás"
        es: "Piedra de Goiás"
        en: "Goiás Stone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.09 ]"

    - Classe: Pedra.Miracema
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Miracema"
        es: "Piedra Miracema"
        en: "Miracema Stone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.11 ]"

    - Classe: Pedra.Madeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Madeira"
        es: "Madera de piedra"
        en: "Stone Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.13 ]"

    - Classe: Pedra.Sabão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Sabão"
        es: "Esteatita"
        en: "Soapstone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.15 ]"

    - Classe: Pedra.Lagoa.Santa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Lagoa Santa"
        es: "Lagoa Santa Stone"
        en: "Lagoa Santa Stone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.17 ]"

    - Classe: Pedra.Cariri
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Pedra Cariri"
        es: "Piedra de Cariri"
        en: "Cariri Stone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.19 ]"

    - Classe: Rochas.de.Quarlzo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Rochas de Quarlzo"
        es: "Rocas de Quarlzo"
        en: "Rocks of Quarlzo"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.50 ]"

    - Classe: Ardósia
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Originada em argila ou xisto submetidos a metamorfismo de baixo grau. Composta por quartzo, mica, clorita. De granulação fina, clivagem em lâminas finas, cores escuras. Usada e telhados, pisos, fachadas, mesas e lousas escolares."
        es: "Se originó en arcilla o lutita sometida a metamorfismo de bajo grado. Compuesto de cuarzo, mica, clorita. De grano fino, escote en hojas finas, colores oscuros. Usados, tejados, suelos, fachadas, mesas y pizarras escolares."
        en: "Originated in clay or shale subjected to low-grade metamorphism. Composed of quartz, mica, chlorite. Fine-grained, cleavage into thin blades, dark colors. Used and roofs, floors, facades, tables and school blackboards."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.50 ]"

    - Classe: Arenito
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Originada em compactação e cimentação de grãos de areia. Composta principalmente por quartzo e feldspato, cimentados por sílica, carbonato ou óxidos de ferro. É porosa e com cores variadas. Usada em revestimentos e reservatórios de água e petróleo."
        es: "Se originó en la compactación y cementación de granos de arena. Compuesto principalmente por cuarzo y feldespato, cementado por sílice, carbonato o óxidos de hierro. Es poroso y de colores variados. Se utiliza en recubrimientos y depósitos de agua y aceite."
        en: "Originated in compaction and cementation of sand grains. Composed mainly of quartz and feldspar, cemented by silica, carbonate or iron oxides. It is porous and with varied colors. Used in coatings and water and oil reservoirs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01.50.03 ]"

    - Classe: Basalto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Originada em lava vulcânica resfriada rapidamente. Composta por silicatos de ferro e magnésio. Cor escura textura fina, muito resistente. Usada em brita para concreto, pavimentação e revestimentos."
        es: "Se originó en lava volcánica enfriada rápidamente. Compuesto por silicatos de hierro y magnesio. Color oscuro, textura fina, muy resistente. Se utiliza en grava para hormigón, pavimentación y recubrimientos."
        en: "Originated in rapidly cooled volcanic lava. Composed of iron and magnesium silicates. Dark color, fine texture, very resistant. Used in gravel for concrete, paving and coatings."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01 ]"

    - Classe: Travertino 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Minerais.Pétreas
        Niv4: Pedras
      Definição:
        pt: "Originado em precipitação de carbonato de cálcio em ambientes de águas termais e cavernas. Composta por calcita, aragonita e limonita. Porosa com veios marcantes, tons bege a marrom. Usada para valorizar revestimentos internos e externos, pisos, escadas, colunas."
        es: "Se originó en la precipitación de carbonato cálcico en manantiales termales y ambientes de cuevas. Compuesto por calcita, aragonita y limonita. Poroso con venas llamativas, tonos beige a marrones. Se utiliza para mejorar recubrimientos internos y exteriores, suelos, escaleras y columnas."
        en: "Originated in precipitation of calcium carbonate in hot springs and cave environments. Composed of calcite, aragonite and limonite. Porous with striking veins, beige to brown tones. Used to enhance internal and external coatings, floors, stairs, columns."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.01 ]"

    - Classe: Combustível
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Combustível"
        es: "Combustible"
        en: "Fuel"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Parafina
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Parafina"
        es: "Parafina"
        en: "Paraffin"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.11.01 ]"

    - Classe: Cera
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Cera"
        es: "Cera"
        en: "Wax"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.11.02 ]"

    - Classe: Gasolina
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Gasolina"
        es: "Gasolina"
        en: "Gasoline"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.30.01.01 ]"

    - Classe: Querosene
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Querosene"
        es: "Queroseno"
        en: "Kerosene"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.30.01.04 ]"

    - Classe: Oleo.Diesel
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Oleo Diesel"
        es: "Diésel"
        en: "Diesel Oil"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.30.01.02 ]"

    - Classe: Oleo.Combustível
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Oleo Combustível"
        es: "Fuelóleo"
        en: "Fuel Oil"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.30.01.03 ]"

    - Classe: Oleo.Mineral
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Petroquímicas
        Niv4: Refinadas
      Definição:
        pt: "Oleo Mineral"
        es: "Aceite mineral"
        en: "Mineral Oil"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.30.30.03 ]"

    - Classe: Argila.Refratária
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Argilas
      Definição:
        pt: "Resiste a altas temperaturas. Usada para tijolos refratários e fornos."
        es: "Resiste las altas temperaturas. Se usa para ladrillos refractarios y hornos."
        en: "Resists high temperatures. Used for refractory bricks and furnaces."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.03 ]"

    - Classe: Argila.Bentonita
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Argilas
      Definição:
        pt: "Usada em perfuração de poços, selagem e impermeabilização."
        es: "Se utiliza en perforaciones de pozos, sellado e impermeabilización."
        en: "Used in well drilling, sealing and waterproofing."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.05 ]"

    - Classe: Argila.Expansiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Argilas
      Definição:
        pt: "Boa plasticidade e retenção de água. Alta capacidade de absorção e expansão."
        es: "Buena plasticidad y retención de líquidos. Alta capacidad de absorción y expansión."
        en: "Good plasticity and water retention. High absorption and expansion capacity."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.07 ]"

    - Classe: Argila.Vermelha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Argilas
      Definição:
        pt: "Rica em óxidos de ferro, coloração avermelhada."
        es: "Rico en óxidos de hierro, de color rojizo."
        en: "Rich in iron oxides, reddish in color."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09 ]"

    - Classe: Argila.Ilita
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Argilas
      Definição:
        pt: "Contém mica, boa resistência mecânica, usada em cerâmica vermelha."
        es: "Contiene mica, buena resistencia mecánica, usada en cerámica roja."
        en: "Contains mica, good mechanical resistance, used in red ceramic."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09.03 ]"

    - Classe: Argila.Caulim
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Argilas
      Definição:
        pt: "Rica em caulinita, coloração branca. Usada em porcelana, papel e cimento."
        es: "Rico en caolinita, de color blanco. Se utiliza en porcelana, papel y cemento."
        en: "Rich in kaolinite, white in color. Used in porcelain, paper and cement."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.03.09.07 ]"

    - Classe: Asfalto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Asfálticas
      Definição:
        pt: "Asfalto"
        es: "Asfalto"
        en: "Asphalt"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.07.01.01 ]"

    - Classe: Asfalto.Polímerizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Asfálticas
      Definição:
        pt: "Asfalto Modificado por Polímero"
        es: "Asfalto modificado con polímeros"
        en: "Polymer Modified Asphalt"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.07.01.02 ]"

    - Classe: Alcatrão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Asfálticas
      Definição:
        pt: "Alcatrão de Carvão"
        es: "Alquitrán de carbón"
        en: "Coal Tar"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.07.03 ]"

    - Classe: Alcatrão.Breu
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Asfálticas
      Definição:
        pt: "Breu Alcatrão de Carvão"
        es: "Poa de alquitrán de carbón"
        en: "Coal Tar Pitch"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.07.03.01 ]"

    - Classe: CP.I
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland Comum. Puro, sem adições além do gesso. Aplicações Comuns."
        es: "Portland Common. Puro, sin añadidos más que yeso. Aplicaciones comunes."
        en: "Portland Common. Pure, with no additions other than plaster. Common Applications."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.01 ]"

    - Classe: CP.IS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland Comum com Adição. Até 5% de material pozolânico. Obras simples, sem exposição agressiva."
        es: "Portland Ordinary con ampliación. Hasta un 5% de material pozzolánico. Obras sencillas, sin exposición agresiva."
        en: "Portland Ordinary with Addition. Up to 5% pozzolanic material. Simple works, without aggressive exposure."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.01.01 ]"

    - Classe: CP.IIE
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland com Escória. Escória granulada de alto-forno (6–34%). Estruturas com menor permeabilidade."
        es: "Portland con escoria. Escoria granulada de alto horno (6–34%). Estructuras con menor permeabilidad."
        en: "Portland with Scum. Granulated blast furnace slag (6–34%). Structures with lower permeability."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.01.02 ]"

    - Classe: CP.IIZ
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland com Pozolana. 6–14% de pozolana. Estruturas que exigem menor calor de hidratação."
        es: "Portland con Pozzolana. 6–14% pozolán. Estructuras que requieren menos calor o hidratación."
        en: "Portland with Pozzolana. 6–14% pozzolan. Structures that require less heat of hydration."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.03 ]"

    - Classe: CP.IIF
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland com Fíler. Adição de fíler calcário (até 10%). Obras marítimas, subterrâneas e industriais."
        es: "Portland con Fíler. Adición de relleno de piedra caliza (hasta un 10%). Obras marítimas, subterráneas e industriales."
        en: "Portland with Fíler. Addition of limestone filler (up to 10%). Maritime, underground and industrial works."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.03.01 ]"

    - Classe: CP.III
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland de Alto-Forno. Alta proporção de escória (35–70%). Uso geral, mais econômico."
        es: "Horno de Alto Aire Portland. Alta proporción de escoria (35–70%). Uso general, más económico."
        en: "Portland Blast Furnace. High proportion of slag (35–70%). General use, more economical."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.03.02 ]"

    - Classe: CP.IV
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland Pozolânico. Alta durabilidade e impermeabilidade. Obras de grande porte, barragens."
        es: "Portland Pozzolanic. Alta durabilidad e impermeabilidad. Grandes obras, presas."
        en: "Portland Pozzolanic. High durability and waterproofness. Large works, dams."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.03.03 ]"

    - Classe: CP.VARI
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Alta Resistência Inicial. Resistência rápida em poucos dias. Obras expostas à água e ambientes agressivos."
        es: "Alta resistencia inicial. Resistencia rápida en unos días. Trabaja expuesto al agua y a entornos agresivos."
        en: "High initial resistance. Fast resistance in a few days. Works exposed to water and aggressive environments."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.05 ]"

    - Classe: CP.RS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Resistente a Sulfatos. Proteção contra ataque químico. Usado em pré-moldados."
        es: "Resistente a los sulfatos. Protección contra ataques químicos. Se usa en prefabricado."
        en: "Sulfate resistant. Protection against chemical attack. Used in precast."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.07 ]"

    - Classe: CP.BC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Baixo Calor de Hidratação. Libera menos calor durante a cura. Obras em contato com solos ou águas sulfatadas."
        es: "Hidratación a baja temperatura. Libera menos calor durante el curado. Trabaja en contacto con suelos o aguas sulfatadas."
        en: "Low Heat Hydration. Releases less heat during curing. Works in contact with soils or sulfated waters."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.09 ]"

    - Classe: CP.B
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias
      Definição:
        pt: "Portland Branco. Cor clara, estética diferenciada. Estruturas massivas como barragens."
        es: "Portland White. Color claro, estética diferenciada. Estructuras masivas como presas."
        en: "Portland White. Light color, differentiated aesthetics. Massive structures such as dams."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.03.11 ]"

    - Classe: Cal
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias.Aereas
      Definição:
        pt: "Cal"
        es: "Lime"
        en: "Lime"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.05.01 ]"

    - Classe: Cal.Virgem
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias.Aereas
      Definição:
        pt: "Cal Virgem"
        es: "Cal viva"
        en: "Quicklime"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.05.02 ]"

    - Classe: Cal.Extinta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias.Aereas
      Definição:
        pt: "Cal Extinta"
        es: "Cal extinguida"
        en: "Extinguished Lime"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.05.03 ]"

    - Classe: Cal.Hidratada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias.Aereas
      Definição:
        pt: "Cal Hidratada"
        es: "Lima hidratada"
        en: "Hydrated Lime"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.05.04 ]"

    - Classe: Cal.Hidráulica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias.Aereas
      Definição:
        pt: "Cal Hidráulica"
        es: "Cal hidráulica"
        en: "Hydraulic Lime"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.05.05 ]"

    - Classe: Gesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Primas
        Niv4: Cimentícias.Aereas
      Definição:
        pt: "Gesso"
        es: "Escayola"
        en: "Plaster"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.05.07 ]"

    - Classe: Plástico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Plástico"
        es: "Plástico"
        en: "Plastic"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07 ]"

    - Classe: Acrilonitrila.Butadieno.Estireno.ABE
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "ABE Acrilonitrila Butadieno Estireno ABE"
        es: "ABE Estireno de Acrilonitrilo Butadieno ABE"
        en: "ABE Acrylonitrile Butadiene Styrene ABE"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.01 ]"

    - Classe: Acrilico.Polimetilmetacrilato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Acrilico Polimetilmetacrilato"
        es: "Polimetilmetacrilato acrílico"
        en: "Acrylic Polymethyl Methacrylate"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.02 ]"

    - Classe: Epóxi
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Epóxi"
        es: "Epoxi"
        en: "Epoxy"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.03 ]"

    - Classe: Poliamida
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Poliamida"
        es: "Poliamida"
        en: "Polyamide"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.04 ]"

    - Classe: Polibutileno.PB
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Polibutileno PB"
        es: "Polibutileno PB"
        en: "Polybutylene PB"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.05 ]"

    - Classe: Fenólico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Fenólico"
        es: "Fenólico"
        en: "Phenolic"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.06 ]"

    - Classe: Policarbonato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Policarbonato"
        es: "Policarbonato"
        en: "Polycarbonate"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.07 ]"

    - Classe: Poliester
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Poliester"
        es: "Poliéster"
        en: "Polyester"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.08 ]"

    - Classe: Polietileno.PE
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Polietileno PE"
        es: "Polietileno PE"
        en: "PE Polyethylene"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Polietileno.Reticulado.PEX
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Polietileno Reticulado PEX"
        es: "Polietileno Reticulado PEX"
        en: "PEX Cross-Linked Polyethylene"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.10 ]"

    - Classe: Poli.Isocianurato
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Poli Isocianurato"
        es: "Poliianianato"
        en: "Poly Isocyanurate"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.11 ]"

    - Classe: Polipropileno
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Polipropileno"
        es: "Polipropileno"
        en: "Polypropylene"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.12 ]"

    - Classe: Polipropileno.Copolímero.Random.PPR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Polipropileno Copolímero Random PPR"
        es: "Copolímero de polipropileno PPR aleatorio"
        en: "Polypropylene Copolymer Random PPR"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.13 ]"

    - Classe: Poliestireno
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Poliestireno"
        es: "Poliestireno"
        en: "Polystyrene"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.14 ]"

    - Classe: Poliuretano
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Poliuretano"
        es: "Poliuretano"
        en: "Polyurethane"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.15 ]"

    - Classe: Cloreto.de.Polivinil.PVC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Cloreto de Polivinil PVC"
        es: "Cloruro de polivinilo PVC"
        en: "Polyvinyl Chloride PVC"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.16 ]"

    - Classe: Cloreto.de.Polivinil.Não.Plastificado.UPVC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Cloreto de Polivinil Não Plastificado UPVC"
        es: "UPVC de policloruro de vinilo sin plastificar"
        en: "Unplasticized Polyvinyl Chloride UPVC"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.17 ]"

    - Classe: Policloreto.de.Vinila.Clorado.CPVC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Policloreto de Vinila Clorado CPVC"
        es: "Cloruro de polivinilo clorado CPVC"
        en: "Chlorinated Polyvinyl Chloride CPVC"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.18 ]"

    - Classe: Fluoreto.de.Polivinilideno
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Fluoreto de Polivinilideno"
        es: "Fluoruro de polivinilideno"
        en: "Polyvinylidene Fluoride"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.19 ]"

    - Classe: Ureia.Formaldeido
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Ureia Formaldeido"
        es: "Urea Formaldehído"
        en: "Urea Formaldehyde"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.20 ]"

    - Classe: Vinil
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Plásticas
        Niv4: Plásticos
      Definição:
        pt: "Ureia Formaldeido"
        es: "Urea Formaldehído"
        en: "Urea Formaldehyde"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.21 ]"

    - Classe: Acido
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Inorgânicas
        Niv4: Inorgânicas.Puras
      Definição:
        pt: "Acido"
        es: "Ácido"
        en: "Acid"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.01 ]"

    - Classe: Álcali
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Inorgânicas
        Niv4: Inorgânicas.Puras
      Definição:
        pt: "Álcali"
        es: "Alcalinos"
        en: "Alkali"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.03 ]"

    - Classe: Sais
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Inorgânicas
        Niv4: Inorgânicas.Puras
      Definição:
        pt: "Sais"
        es: "Sales"
        en: "Salts"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.60.05 ]"

    - Classe: Madeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Material extraído de árvores."
        es: "Material extraído de árboles."
        en: "Material extracted from trees."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01 ]"

    - Classe: Madeira.Resinosa
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira Resinosa"
        es: "Madera blanda"
        en: "Softwood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01 ]"

    - Classe: Madeira.de.Pinus
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Pinus"
        es: "Pino"
        en: "Pine Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.01 ]"

    - Classe: Madeira.de.Peroba
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Peroba"
        es: "Peroba Wood"
        en: "Peroba Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.02 ]"

    - Classe: Madeira.de.Mogno
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Mogno"
        es: "Madera de caoba"
        en: "Mahogany Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.03 ]"

    - Classe: Madeira.de.Cedro.Vermelho.Ocidental
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Cedro Vermelho Ocidental"
        es: "Madera de cedro rojo occidental"
        en: "Western Red Cedar Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.04 ]"

    - Classe: Madeira.de.Angelim.Pedra
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Angelim Pedra"
        es: "Piedra de madera de Angelim"
        en: "Angelim Wood Stone"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.05 ]"

    - Classe: Madeira.de.Cedro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Cedro"
        es: "Madera de cedro"
        en: "Cedar Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.06 ]"

    - Classe: Madeira.de.Cerejeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Cerejeira"
        es: "Madera de cerezo"
        en: "Cherry Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.07 ]"

    - Classe: Madeira.de.Pau.Marfim
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Pau Marfim"
        es: "Madera de marfil"
        en: "Ivory Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.08 ]"

    - Classe: Madeira.de.Pequiá
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Pequiá"
        es: "Madera de Pequiá"
        en: "Pequiá wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.09 ]"

    - Classe: Madeira.de.Sucupira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Sucupira"
        es: "Bosque de Sucupira"
        en: "Sucupira Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.01.10 ]"

    - Classe: Madeira.de.Madeira.de.Lei
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Madeira de Lei"
        es: "Madera de hoja dura"
        en: "Hardwood Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03 ]"

    - Classe: Madeira.de.Carvalho.Branco
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Carvalho Branco"
        es: "Madera de Roble Blanco"
        en: "White Oak Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.01 ]"

    - Classe: Madeira.de.Carvalho.Vermelho
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Carvalho Vermelho"
        es: "Bosque de Roble Rojo"
        en: "Red Oak Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.02 ]"

    - Classe: Madeira.de.Bordo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Bordo"
        es: "Madera de arce"
        en: "Maple Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.03 ]"

    - Classe: Madeira.de.Curupixá
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Curupixá"
        es: "Madera de Curupixá"
        en: "Curupixá Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.04 ]"

    - Classe: Madeira.de.Goiabão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Goiabão"
        es: "Bosque de Guiaba"
        en: "Guava Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.05 ]"

    - Classe: Madeira.de.Ipê
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Ipê"
        es: "Bosque de Ipê"
        en: "Ipê Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.06 ]"

    - Classe: Madeira.de.Jatobá
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Jatobá"
        es: "Bosque Jatoba"
        en: "Jatoba Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.07 ]"

    - Classe: Madeira.de.Louro.Vermelho
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Louro Vermelho"
        es: "Madera de laurel rojo"
        en: "Red Laurel Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.08 ]"

    - Classe: Madeira.de.Marupá
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Marupá"
        es: "Bosque de Marupá"
        en: "Marupá wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.09 ]"

    - Classe: Madeira.de.Massaranduba
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Massaranduba"
        es: "Bosque de Massaranduba"
        en: "Massaranduba Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.10 ]"

    - Classe: Madeira.de.Muiracatira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Muiracatira"
        es: "Bosque de Muiracatira"
        en: "Muiracatira Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.11 ]"

    - Classe: Madeira.de.Pau.Amarelo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Pau Amarelo"
        es: "Yellowwood Wood"
        en: "Yellowwood Wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.12 ]"

    - Classe: Madeira.de.Cumarú
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Cumarú"
        es: "Madera de cumarú"
        en: "Cumarú wood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.13 ]"

    - Classe: Madeira.de.Jacarandá
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Madeiras
      Definição:
        pt: "Madeira de Jacarandá"
        es: "Palisandro"
        en: "Rosewood"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.03.01.03.14 ]"

    - Classe: Algodão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Algodão"
        es: "Algodón"
        en: "Cotton"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.40.03 ]"

    - Classe: Juta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Juta"
        es: "Yute"
        en: "Jute"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.40.05 ]"

    - Classe: Cortiça
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Cortiça"
        es: "Corcho"
        en: "Cork"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.40.07 ]"

    - Classe: Bambu
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Bambu"
        es: "Bambú"
        en: "Bamboo"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.05.01 ]"

    - Classe: Grama
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Grama"
        es: "Césped"
        en: "Grass"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.05.02 ]"

    - Classe: Linho
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Linho"
        es: "Lino"
        en: "Linen"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.05.03 ]"

    - Classe: Vime
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Vime"
        es: "Mimbre"
        en: "Wicker"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.05.04 ]"

    - Classe: Palha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Gramíneas
      Definição:
        pt: "Palha"
        es: "Paja"
        en: "Straw"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.05.05 ]"

    - Classe: Celulose
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Têxteis
      Definição:
        pt: "Celulose"
        es: "Celulosa"
        en: "Cellulose"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.01.01 ]"

    - Classe: Papel
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Têxteis
      Definição:
        pt: "Papel"
        es: "Papel"
        en: "Paper"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.01.03 ]"

    - Classe: Têxtil
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vegetais
        Niv4: Têxteis
      Definição:
        pt: "Têxtil"
        es: "Textil"
        en: "Textile"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.30.01.05 ]"

    - Classe: Vídro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vítreas
        Niv4: Vítreos
      Definição:
        pt: "Vídro"
        es: "Vidrio"
        en: "Glass"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.11.01.01 ]"

    - Classe: Porcelana.Esmaltada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Materialidade
        Niv3: Matérias.Vítreas
        Niv4: Vítreos
      Definição:
        pt: "Porcelana Esmaltada"
        es: "Porcelana vidriada"
        en: "Glazed Porcelain"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M.20.10.11.01.02 ]"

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

    - Classe: Catálogo.Obra
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Obra
        Niv3: Produtos.Usados
        Niv4: Catálogos.Usados
      Definição:
        pt: "Material catalogado e usado na obra concreta."
        es: "Material catalogado y usado efectivamente en la obra."
        en: "Material catalogued and effectively used in the work."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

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
          descrição: "Projeto A"
          categoria.revit: "[ OST_ProjectInformation : OST_ProjectBasePoint : OST_SitePoint : OST_SharedBasePoint ]"
          classe.ifc: "[ IfcProject : IfcText : IfcLabel ]"

    - Indivíduo:
        nome: Catálogo.Cimentos
        classe: Catálogo.Obra
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Materiais usados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"

    - Indivíduo:
        nome: Catálogo.Cerâmicos
        classe: Catálogo.Obra
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Materiais usados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"

    - Indivíduo:
        nome: Catálogo.Madeiras
        classe: Catálogo.Obra
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Materiais usados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"

    - Indivíduo:
        nome: Catálogo.Plásticos
        classe: Catálogo.Obra
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Materiais usados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"

    - Indivíduo:
        nome: Catálogo.Vidros
        classe: Catálogo.Obra
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Materiais usados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"

    - Indivíduo:
        nome: Mat.Cimentos
        classe: Cimentícias
        Fatos:
          é.pertencente.a: "Catálogo.Cimentos"
          descrição: "Cimentos catalogados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
          código.abnt: "[ 0M.20.10.05 ]"

    - Indivíduo:
        nome: Mat.Cerâmicos
        classe: Cerâmicas.Brancas
        Fatos:
          é.pertencente.a: "Catálogo.Cerâmicos"
          descrição: "Cerâmicas catalogadas no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
          código.abnt: "[ 0M.20.10.03.09 ]"

    - Indivíduo:
        nome: Mat.Madeiras
        classe: Madeiras
        Fatos:
          é.pertencente.a: "Catálogo.Madeiras"
          descrição: "Madeiras catalogadas no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
          código.abnt: "[ 0M.20.30.03.01 ]"

    - Indivíduo:
        nome: Mat.Vidros
        classe: Vítreos
        Fatos:
          é.pertencente.a: "Catálogo.Vidros"
          descrição: "Vidros catalogados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
          código.abnt: "[ 0M.20.10.11.01 ]"

    - Indivíduo:
        nome: Mat.Plásticos
        classe: Matérias.Plásticas
        Fatos:
          é.pertencente.a: "Catálogo.Plásticos"
          descrição: "Plásticos catalogados no Projeto A"
          categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
          classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
          código.abnt: "[ 0M.20.60.07 ]"

---
