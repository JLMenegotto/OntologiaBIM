---
type: Circulacao
título: Arquivo de consulta do tema Circulacao
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:19:08
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:59:39"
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

    - Classe: Inclinação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Acessibilidade
        Niv4: Acessibilidade
      Definição:
        pt: "Valor de inclinação de projeto da rampa"
        es: "Valor de la pendiente de diseño de rampa"
        en: "Ramp design slope value"
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRamp ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Inclinação.Acessível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Acessibilidade
        Niv4: Acessibilidade
      Definição:
        pt: "Valor de inclinação normativa de rampas acessíveis."
        es: "Valor normativo de pendiente para rampas accesibles."
        en: "Normative slope value for accessible ramps."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRamp ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Inclinação.Veicular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Acessibilidade
        Niv4: Acessibilidade
      Definição:
        pt: "Valor de inclinação normativa de rampas veiculares em estacionamentos."
        es: "Valor normativo de pendiente para rampas de vehículos en aparcamientos."
        en: "Normative slope value for vehicle ramps in parking lots."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRamp ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Elevador.Hidráulico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Elevador para poucos andares sem transporte de cargas pesadas"
        es: "Ascensor para pocos pisos sin transporte de cargas pesadas"
        en: "Elevator to a few floors without carrying heavy loads"
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Elevador.Convencional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Elevador é um equipamento mecânico para uma ligação de circulação vertical para pessoas, veículos ou produtos."
        es: "Ascensor es um equipo mecánico para establecer conexión de circulación vertical para personas, vehículos o productos."
        en: "Elevator is a mechanical equipment for a vertical circulation connection for people, vehicles or products."
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Elevador.MR
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Elevador de tração com casa de máquinas"
        es: "Ascensor de tracción con sala de máquinas"
        en: "Traction Elevator with Machine Room"
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Elevador.MRL
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Elevador com roldana de içamento sem casa de máquinas"
        es: "Ascensor con sistema de izamiento mediante roldana y sin sala de máquinas"
        en: "Elevator with hoisting pulley without machine room"
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Montacarga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Montacarga é um equipamento mecânico para uma ligação de circulação vertical para equipamentos ou produtos."
        es: "Ascensor es um equipo mecánico para establecer conexión de circulación vertical para equipamientos o productos."
        en: "Load mount is a mechanical equipment for a vertical circulation connection for equipment or products."
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.06 ]"

    - Classe: Plataforma.de.Elevação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Plataforma de elevação"
        es: "Plataforma"
        en: "Lifting Platform"
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Plataforma.Articulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Plataforma de elevação articulada"
        es: "Plataforma de elevación articulada"
        en: "Articulated lifting platform"
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Plataforma.Cesto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Plataforma de elevação com cesto"
        es: "Plataforma de elevación con cesto"
        en: "Basket lifting platform"
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Acessório.Maquinária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Elevadores
      Definição:
        pt: "Acessório Mecânico"
        es: "Accesorio mecánico"
        en: "Mechanical Accessory"
      Elementos:
        categoria.revit: "[ MechanicalEquipment ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Escada.Contorno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Contorno"
        es: "Escaleras: líneas externas."
        en: "Contour Staircase"
      Elementos:
        categoria.revit: "[ OST_StairsOutlines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Contorno.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Contorno Projeção"
        es: "Escaleras: líneas exteriores por encima del corte."
        en: "Stair Contour Projection"
      Elementos:
        categoria.revit: "[ OST_StairsOutlinesAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Seta.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Seta Projeção"
        es: "Escaleras: línea de camino por encima del corte."
        en: "Ladder Arrow Projection"
      Elementos:
        categoria.revit: "[ OST_StairsPathsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Degrau.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Degrau Linha"
        es: "Escaleras: líneas de espejos."
        en: "Stair Step Line"
      Elementos:
        categoria.revit: "[ OST_StairsRiserLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Degrau.Linha.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Degrau Linha Projeção"
        es: "Escaleras: líneas de espejo por encima del corte."
        en: "Ladder Step Line Projection"
      Elementos:
        categoria.revit: "[ OST_StairsRiserLinesAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Esboço.Limite
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Limite"
        es: "Escaleras esbozadas: líneas de contorno."
        en: "Ladder Outline Limit"
      Elementos:
        categoria.revit: "[ OST_StairsSketchBoundaryLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Esboço.Patamar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Patamar"
        es: "Escaleras esbozadas: líneas de rellano."
        en: "Ladder Sketch Landing"
      Elementos:
        categoria.revit: "[ OST_StairsSketchLandingCenterLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Esboço.Caminho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Caminho"
        es: "Escaleras esbozadas: líneas de camino."
        en: "Ladder Sketch Path"
      Elementos:
        categoria.revit: "[ OST_StairsSketchPathLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Esboço.Degraus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Degraus"
        es: "Escaleras esbozadas: líneas de espejos."
        en: "Stair Sketch Steps"
      Elementos:
        categoria.revit: "[ OST_StairsSketchRiserLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Esboço.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Lances"
        es: "Escaleras esbozadas: tirar líneas."
        en: "Stair Sketch Flights"
      Elementos:
        categoria.revit: "[ OST_StairsSketchRunLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Suporte"
        es: "Soporte de escalera"
        en: "Ladder Support"
      Elementos:
        categoria.revit: "[ OST_StairsSupports ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Suporte.Lateral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Suporte Lateral"
        es: "Soporte lateral de escalera"
        en: "Ladder Side Support"
      Elementos:
        categoria.revit: "[ OST_StairsStringerCarriage ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Suporte.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Suporte Projeção"
        es: "Proyección de soporte de escalera"
        en: "Ladder Support Projection"
      Elementos:
        categoria.revit: "[ OST_StairsSupportsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Degraus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Degraus"
        es: "Escalones"
        en: "Stair Steps"
      Elementos:
        categoria.revit: "[ OST_StairsTrisers ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Convencional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada é uma circulação vertical que permite que os ocupantes de um edifício se dirigirem a outros andares caminhando, sem utilizar elevadores."
        es: "Las escaleras son una circulación vertical que permite a los ocupantes de um prédio se dirigir a otros pisos caminando, sem utilizar ascensores."
        en: "A staircase is a vertical circulation that allows the occupants of a building to move to other floors by walking, without using elevators."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStair ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Marinheira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada tipo marinheiro, composta por uma série de barras ou degraus entre dois elementos verticais. Pode ter gaiola de proteção."
        es: "Escalera tipo marinero, compuesta por una serie de barras o peldaños entre dos elementos verticales. Puede tener una jaula antivuelco."
        en: "Sailor-type ladder, composed of a series of bars or steps between two vertical elements. It can have a roll cage."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairLADDER ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Caracol
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada em formato circular, muitas vezes sem patamares."
        es: "Escalera circular, a menudo sin descansillos."
        en: "Circular staircase, often without landings."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairSPIRAL_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.T
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada com um lance reto central que se divide em dois lances laterais a 90°."
        es: "Escalera con un tramo recto central que se divide en dos tramos laterales a 90°."
        en: "Staircase with a central straight flight that divides into two lateral flights at 90°."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairDOUBLE_RETURN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada fazendo uma curva de 180°, consistindo em dois lances retos conectados por um patamar de meio espaço."
        es: "Escalera que realiza un giro de 180°, que consta de dos tramos rectos conectados por un rellano de medio espacio."
        en: "Staircase making a 180° turn, consisting of two straight flights connected by a half-space landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairHALF_TURN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.U.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada que consiste num lance com um meio enrolador, que faz uma curva de 180°."
        es: "Escalera que consiste en un vuelo con un medio sinuoso, que realiza un giro de 180°."
        en: "Ladder consisting of a flight with a winding medium, which makes a 180° turn."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairHALF_WINDING_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.L
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de 2 lances retos conectados por 1 patamar plano."
        es: "Escalera de 2 tramos rectos conectados por 1 descanso plano."
        en: "Ladder of 2 straight flights connected by 1 flat landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairQUARTER_TURN_STAIR"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.L.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de 2 lances retos conectados por 1 patamar de degrais compensados."
        es: "Escalera de 2 tramos rectos conectados por 1 descanso de escalones compensados."
        en: "Ladder of 2 straight flights connected by 1 landing of compensated steps."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairQUARTER_WINDING_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.3.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de 3 lances retos conectados por 2 patamares planos."
        es: "Escalera de 3 tramos rectos conectados por 2 descansos planos."
        en: "Ladder of 3 straight flights connected by 2 flat landings."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_QUARTER_TURN_STAIR"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.3.Lances.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de 3 lances retos conectados por 2 patamares de degraus compendados."
        es: "Escalera de 3 tramos rectos conectados por 2 descansos de escalones terminados."
        en: "Staircase of 3 straight flights connected by 2 landings of completed steps."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_QUARTER_WINDING_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.4.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de 4 lances retos conectados por 3 patamares planos."
        es: "Escalera con 4 tramos rectos conectados por 3 descansos planos."
        en: "Ladder with 4 straight flights connected by 3 flat landings."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTHREE_QUARTER_TURN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.4.Lances.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de 4 lances retos conectados por 3 patamares de degraus compendados."
        es: "Escalera con 4 tramos rectos conectados por 3 descansos de escalones terminados."
        en: "Staircase with 4 straight flights connected by 3 levels of completed steps."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTHREE_QUARTER_WINDING_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Reta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de um lance reto entre dois andares."
        es: "Escalera de un tramo recto entre dos plantas."
        en: "Staircase of a straight flight between two floors."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairSTRAIGHT_RUN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Reta.Dois.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de dois lances retos alinhados com um patamar intermediário."
        es: "Escalera de dos tramos rectos alineados con un descanso intermedio."
        en: "Staircase of two straight flights aligned with an intermediate landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_STRAIGHT_RUN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Curva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada curva que se estende de um nível."
        es: "Escalera curva que se extiende desde un nivel."
        en: "Curved staircase extending from one level."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairCURVED_RUN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Curva.2.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada curva que se estende de um nível dividida em dois lances com patamar intermediário."
        es: "Escalera curva que se extiende desde un nivel dividido en dos tramos con descanso intermedio."
        en: "Curved staircase that extends from one level divided into two flights with intermediate landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_CURVED_RUN_STAIR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Multiplos.Andares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada de múltiples andares."
        es: "Escalera de varios pisos."
        en: "Multi-storey staircase."
      Elementos:
        categoria.revit: "[ OST_MultistoryStairs ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Patamar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Patamar"
        es: "Escalera: rellano."
        en: "Landing Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsLandings ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Naris
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Naris"
        es: "Escalera: proyección del borde del escalón."
        en: "Naris Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsNosingLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Naris.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Naris Projeção"
        es: "Escaleras: proyección del borde del escalón por encima del corte."
        en: "Naris Projection Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsNosingLinesAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Lance
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Escada Lance"
        es: "Escaleras: trecho."
        en: "Ladder Throw"
      Elementos:
        categoria.revit: "[ OST_StairsRuns ]"
        classe.ifc: "[ IfcStairFlight ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Lance.Escada.Curvo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com linha de percurso curva."
        es: "Tramo de escaleras con línea de recorrido curva."
        en: "Flight of stairs with curved travel line."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightCURVED ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Lance.Escada.Livre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com uma linha de percurso de forma livre (e limites externos)."
        es: "Tramo de escaleras con una línea de camino de forma libre (y límites exteriores)."
        en: "Run of stairs with a free-form path line (and outer boundaries)."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightFREEFORM ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Lance.Escada.Espiral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com linha de caminhada circular ou elíptica."
        es: "Tramo de escaleras con línea de paso circular o elíptica."
        en: "Flight of stairs with circular or elliptical walking line."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightSPIRAL ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Lance.Escada.Reto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com uma linha de percurso reta."
        es: "Tramo de escaleras con línea recta de recorrido."
        en: "Flight of stairs with a straight line of travel."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightSTRAIGHT ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Lance.Escada.Compensado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com uma linha de percurso incluindo seções retas e curvas."
        es: "Tramo de escaleras con una línea de camino que incluye tramos rectos y curvos."
        en: "Flight of stairs with a path line including straight and curved sections."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightWINDER ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Rampa.Convencional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa é uma passagem inclinada que proporciona uma ligação de circulação para pessoas ou veículos. Para ABNT NBR 9050 de acessibilidade a inclinação longitudinal máxima de 8,33% (1:12) em novos projetos."
        es: "Una rampa es una pasarela inclinada que proporciona un enlace de tráfico para personas o vehículos. Para ABNT NBR 9050 de acesibilidad la inclinación longitudinal máxima de 8,33% (1:12) en nuevos proyectos."
        en: "A ramp is an inclined walkway that provides a traffic link for people or vehicles. For ABNT NBR 9050 of accessibility the maximum longitudinal inclination of 8.33% (1:12) in new projects."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRamp ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.Reta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa reta composta por um lance único."
        es: "Rampa recta compuesta por un trecho."
        en: "Straight ramp consisting of a single flight."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampSTRAIGHT_RUN_RAMP ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.Reta.2.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa reta composta por dois lances retos alinhados com patamar intermediário."
        es: "Rampa recta compuesta por dos trechos alineados con descanso intermediário."
        en: "Straight ramp composed of two straight flights aligned with an intermediate landing."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampTWO_STRAIGHT_RUN_RAMP ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.Espiral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa com formato circular ou elíptico."
        es: "Rampa con formato circular o elíptico."
        en: "Ramp with circular or elliptical shape."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampSPIRAL_RAMP ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa fazendo uma volta de 180°, consistindo em dois lances retos conectados por um único patamar de descanso."
        es: "Rampa de um retorno de 180°, consistiendo en dos trechos rectos conectados por un único descanso."
        en: "Ramp making a 180° turn, consisting of two straight flights connected by a single resting landing."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampHALF_TURN_RAMP ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.U.Longa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa fazendo uma volta de 180°, consistindo em três lances retos conectados por dois patamares de descanso."
        es: "Rampa de um retorno de 180°, consistindo en tres trechos rectos conectados por dos descansos."
        en: "Ramp making a 180° turn, consisting of three straight flights connected by two rest landings."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampTWO_QUARTER_TURN_RAMP ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.L
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampa fazendo uma curva de 90 °, consistindo em dois lances retos conectados por um patamar de descanso."
        es: "Rampa en 90°, consistiendo en dos trechos rectos conectados por un descanso."
        en: "Ramp making a 90° turn, consisting of two straight flights connected by a resting landing."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampQUARTER_TURN_RAMP ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.Incompleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampas: incompletas."
        es: "Rampas: incompletas."
        en: "Ramps: incomplete."
      Elementos:
        categoria.revit: "[ OST_RampsIncomplete ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.Suporte.Lateral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampas: suporte lateral."
        es: "Rampas: suporte lateral."
        en: "Ramps: Side support."
      Elementos:
        categoria.revit: "[ OST_RampsStringer ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Rampa.Suporte.Lateral.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Rampas: suporte lateral projeção cortada."
        es: "Rampas: suporte lateral projección cortada."
        en: "Ramps: side projection support cut out."
      Elementos:
        categoria.revit: "[ OST_RampsStringerAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Lance.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Trecho reto contínuo de rampa entre dois patamares."
        es: "Trecho recto continuo de rampa entre dos descansos."
        en: "Continuous straight stretch of ramp between two levels."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampFlight ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Lance.Curvo.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Trecho curvo contínuo de rampa entre dois patamares."
        es: "Trecho curvo continuo de rampa entre dos descansos."
        en: "Continuous curved section of ramp between two levels."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampFlightSPIRAL"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Lance.Reto.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Circulação
        Niv4: Rampas
      Definição:
        pt: "Lance de rampa reto."
        es: "Trecho de rampa recto."
        en: "Straight ramp throw."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampFlightSTRAIGHT ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Guardacorpo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas."
        es: "Guardacuerpos de escaleras, rampas e balcones."
        en: "Railings for stairs, ramps and balconies."
      Elementos:
        categoria.revit: "[ OST_Railings ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: balaústre."
        es: "Barandillas para escaleras, rampas y balcones: balaustre."
        en: "Railings for stairs, ramps and balconies: baluster."
      Elementos:
        categoria.revit: "[ OST_RailingBalusterRail ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Balaústre.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: balaústre."
        es: "Barandillas para escaleras, rampas y balcones: balaustre."
        en: "Railings for stairs, ramps and balconies: baluster."
      Elementos:
        categoria.revit: "[ OST_RailingBalusterRailCut ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingHandRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Corrimão.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingHandRailAboveCut ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Corrimão.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão superior."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos superiores."
        en: "Railings for stairs, ramps and balconies: upper handrails."
      Elementos:
        categoria.revit: "[ OST_RailingTopRail"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Corrimão.Superior.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corte superior."
        es: "Barandillas para escaleras, rampas y balcones: corte superior."
        en: "Railings for stairs, ramps and balconies: top cut."
      Elementos:
        categoria.revit: "[ OST_RailingTopRailAboveCut ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Percurso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingRailPathLines ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Extensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingRailPathExtensionLines ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Corrimão.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: suporte do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: soporte de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail support."
      Elementos:
        categoria.revit: "[ OST_RailingSupport ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Corrimão.Final
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: terminação do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: terminación de la barandilla."
        en: "Railings for stairs, ramps and balconies: termination of the handrail."
      Elementos:
        categoria.revit: "[ OST_RailingTermination ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo da escada ou varandas."
        es: "Barandilla de escalera o balcones"
        en: "Stair railing or balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailing ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Escada.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo da escadas ou varandas projeção."
        es: "Barandilla de escalera o balcones de proyección"
        en: "Railing of the stairs or projection balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailingAboveCut ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Escada.Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo balaústre."
        es: "Balaustre de la barandilla"
        en: "Baluster railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingBaluster ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Escada.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo corrimão."
        es: "Pasamanos de la barandilla"
        en: "Handrail railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Rampas
      Definição:
        pt: "Guardacorpo da escada ou varandas."
        es: "Barandilla de escalera o balcones"
        en: "Stair railing or balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailing ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Rampa.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Rampas
      Definição:
        pt: "Guardacorpo da escadas ou varandas projeção."
        es: "Barandilla de escalera o balcones de proyección"
        en: "Railing of the stairs or projection balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailingAboveCut ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Rampa.Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Rampas
      Definição:
        pt: "Guardacorpo balaústre."
        es: "Balaustre de la barandilla"
        en: "Baluster railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingBaluster ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Rampa.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Rampas
      Definição:
        pt: "Guardacorpo corrimão."
        es: "Pasamanos de la barandilla"
        en: "Handrail railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Varanda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Varandas
      Definição:
        pt: "Guardacorpo da escada ou varandas."
        es: "Barandilla de escalera o balcones"
        en: "Stair railing or balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailing ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Varanda.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Varandas
      Definição:
        pt: "Guardacorpo da escadas ou varandas projeção."
        es: "Barandilla de escalera o balcones de proyección"
        en: "Railing of the stairs or projection balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailingAboveCut ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Varanda.Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Varandas
      Definição:
        pt: "Guardacorpo balaústre."
        es: "Balaustre de la barandilla"
        en: "Baluster railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingBaluster ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Varanda.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Varandas
      Definição:
        pt: "Guardacorpo corrimão."
        es: "Pasamanos de la barandilla"
        en: "Handrail railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Sistema
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: sistema de corrimão."
        es: "Barandillas para escaleras, rampas y balcones: sistema de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail system."
      Elementos:
        categoria.revit: "[ OST_RailingSystem ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Balaustre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: sistema de balaústre."
        es: "Barandillas para escaleras, rampas y balcones: sistema de balaustres."
        en: "Railings for stairs, ramps and balconies: baluster system."
      Elementos:
        categoria.revit: "[ OST_RailingSystemBaluster ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingSystemHandRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: grampo do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: abrazadera de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail clamp."
      Elementos:
        categoria.revit: "[ OST_RailingSystemHandRailBracket ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Acessório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: acessório do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: accesorio de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail accessory."
      Elementos:
        categoria.revit: "[ OST_RailingSystemHardware ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: painel do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: panel de barandilla."
        en: "Railings for stairs, ramps and balconies: handrail panel."
      Elementos:
        categoria.revit: "[ OST_RailingSystemPanel ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Poste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: poste do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: poste de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail post."
      Elementos:
        categoria.revit: "[ OST_RailingSystemPost ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Trilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: trilho do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: barandilla de barandilla."
        en: "Railings for stairs, ramps and balconies: railing rail."
      Elementos:
        categoria.revit: "[ OST_RailingSystemRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Segmento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: segmento do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: segmento de barandilla."
        en: "Railings for stairs, ramps and balconies: handrail segment."
      Elementos:
        categoria.revit: "[ OST_RailingSystemSegment ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Finalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: terminação do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: terminación de la barandilla."
        en: "Railings for stairs, ramps and balconies: termination of the handrail."
      Elementos:
        categoria.revit: "[ OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Trilho.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão superior."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos superiores."
        en: "Railings for stairs, ramps and balconies: upper handrails."
      Elementos:
        categoria.revit: "[ OST_RailingSystemTopRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Guardacorpo.Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Proteção
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: transição do corrimão."
        es: "Barandillas de escaleras, rampas y balcones: transición de la barandilla."
        en: "Railings of stairs, ramps and balconies: transition of the handrail."
      Elementos:
        categoria.revit: "[ OST_RailingSystemTransition ]"
        classe.ifc: "[ IfcRailing ]"
      Códigos:
        código.abnt: "[ 3E.08.04.10 ]"

    - Classe: Caminho.Nós
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Trajetos
        Niv4: Trajetos
      Definição:
        pt: "Layout - Nodos"
        es: "Disposición - Nodos"
        en: "Layout - Nodes"
      Elementos:
        categoria.revit: "[ OST_LayoutNodes ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Caminho.Trajeto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Trajetos
        Niv4: Trajetos
      Definição:
        pt: "Layout - Bases do caminho"
        es: "Diseño - Bases de Ruta"
        en: "Layout - Bases of the path"
      Elementos:
        categoria.revit: "[ OST_PathOfTravelLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Caminho.Tubulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.de.Trajetos
        Niv4: Trajetos
      Definição:
        pt: "Layout - Bases do trazado de tubulações"
        es: "Diseño - Conceptos básicos sobre la disposición de tuberías"
        en: "Layout - Bases of the pipe brought"
      Elementos:
        categoria.revit: "[ OST_LayoutPathBase_Pipings ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Escada.Interrupção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Interrupção"
        es: "Escaleras: marca de interrupción."
        en: "Ladder Interruption"
      Elementos:
        categoria.revit: "[ OST_StairsCutMarks ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Escada.Interrupção.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Interrupção Projeção"
        es: "Escaleras: marca de interrupción por encima del corte."
        en: "Ladder Interruption Projection"
      Elementos:
        categoria.revit: "[ OST_StairsCutMarksAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Numeração.Degraus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Degraus Numeração"
        es: "Numeración de escalones de escalera"
        en: "Ladder Steps Numbering"
      Elementos:
        categoria.revit: "[ OST_StairsTriserNumbers ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Seta.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Seta"
        es: "Escaleras: línea de camino."
        en: "Arrow Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsPaths ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Seta.Escada.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Seta Projeção"
        es: "Escaleras: línea de camino por encima del corte."
        en: "Ladder Arrow Projection"
      Elementos:
        categoria.revit: "[ OST_StairsPathsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Seta.Desce.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Seta Desce"
        es: "Escalera flecha bajada"
        en: "Ladder Arrow Descends"
      Elementos:
        categoria.revit: "[ OST_StairsDownArrows ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Seta.Sobe.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Seta Sobe"
        es: "Escalera flechas de subida"
        en: "Ladder Arrow Climbs"
      Elementos:
        categoria.revit: "[ OST_StairsUpArrows ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Texto.Desce.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Texto Desce"
        es: "Texto Bajar de escaleras"
        en: "Text Ladder Descends"
      Elementos:
        categoria.revit: "[ OST_StairsDownText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Texto.Sobe.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Escadas.Símbolos
      Definição:
        pt: "Escada Texto Sobe"
        es: "Texto Subir de escaleras"
        en: "Text Ladder Climbs"
      Elementos:
        categoria.revit: "[ OST_StairsUpText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Projeção.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Rampas.Símbolos
      Definição:
        pt: "Rampas: projeção cortada."
        es: "Rampas: projección cortada."
        en: "Ramps: Cut projection."
      Elementos:
        categoria.revit: "[ OST_RampsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Seta.Desce.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Rampas.Símbolos
      Definição:
        pt: "Rampas: seta de descida."
        es: "Rampas: flecha de bajada."
        en: "Ramps: downhill arrow."
      Elementos:
        categoria.revit: "[ OST_RampsDownArrow ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Seta.Sobe.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Rampas.Símbolos
      Definição:
        pt: "Rampas: seta de subida."
        es: "Rampas: flecha de subida."
        en: "Ramps: Up arrow."
      Elementos:
        categoria.revit: "[ OST_RampsUpArrow ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Texto.Desce.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Rampas.Símbolos
      Definição:
        pt: "Rampas: texto de descida."
        es: "Rampas: texto de bajada."
        en: "Ramps: Downhill text."
      Elementos:
        categoria.revit: "[ OST_RampsDownText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Texto.Sobe.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Elementos.Simbólicos
        Niv4: Rampas.Símbolos
      Definição:
        pt: "Rampas: texto de subida."
        es: "Rampas: texto de subida."
        en: "Ramps: Ascent text."
      Elementos:
        categoria.revit: "[ OST_RampsUpText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

    - Classe: Escada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Circulação
        Niv3: Circulações.Projetadas
        Niv4: Circulações.Verticais
      Definição:
        pt: "Escada existente no prédio."
        es: "Escalera existente en el edificio."
        en: "Existing staircase in the building."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStair ]"
      Códigos:
        código.abnt: "[ 3E.08.06.04 ]"

    - Classe: Elevador
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Circulação
        Niv3: Circulações.Projetadas
        Niv4: Circulações.Verticais
      Definição:
        pt: "Elevador existente no prédio."
        es: "Ascensor existente en el edificio."
        en: "Existing elevator in the building."
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Plataforma
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Circulação
        Niv3: Circulações.Projetadas
        Niv4: Circulações.Verticais
      Definição:
        pt: "Plataforma de elevação existente no prédio."
        es: "Plataforma elevadora existente en el edificio."
        en: "Lifting platform in the building."
      Elementos:
        categoria.revit: "[ MechanicalEquipment : OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"
      Códigos:
        código.abnt: "[ 3E.08.06.10.02 ]"

    - Classe: Rampa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Circulação
        Niv3: Circulações.Projetadas
        Niv4: Circulações.Verticais
      Definição:
        pt: "Rampa existente no prédio."
        es: "Rampa existente en el edificio."
        en: "Existing ramp in the building."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRamp ]"
      Códigos:
        código.abnt: "[ 3E.08.06.02 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: Proj_A
        classe: Projeto
        Fatos:
          descrição: "O projeto concreto"
          nome: "Projeto A"
          código: "PRJ01"

    - Indivíduo:
        nome: Prj_Circ
        classe: De.Circulação
        Fatos:
          é.pertencente.a: "Proj_A"
          descrição: "O projeto de circulação concreto"
          nome: "Layout de circulação do projeto"
          código: "PRJCIRC"

    - Indivíduo:
        nome: IAC
        classe: Inclinação.Acessível
        Fatos:
          é.usada.em: "Rampa.Padrão"
          descrição: "Define um valor de inclinação de rampa acessível"
          inclinação.máxima: "0,05"

    - Indivíduo:
        nome: IAV
        classe: Inclinação.Veicular
        Fatos:
          é.usada.em: "Rampa.Veicular"
          descrição: "Define um valor de inclinação de rampa para veículos"
          inclinação.máxima: "0,2"

    - Indivíduo:
        nome: Rampa.R
        classe: Rampa.Reta
        Fatos:
          é.usada.em: "Rampa.Padrão"
          descrição: "Um tipo de escada conceitual"

    - Indivíduo:
        nome: Rampa.E
        classe: Rampa.Espiral
        Fatos:
          é.usada.em: "Rampa.Veicular"
          descrição: "Um tipo de escada conceitual"

    - Indivíduo:
        nome: Rampa.Padrão
        classe: Rampa
        Fatos:
          é.formato: "Rampa.R"
          é.inclinação: "IAC"
          descrição: "Um tipo de escada concreta do projeto"

    - Indivíduo:
        nome: Rampa.Veicular
        classe: Rampa
        Fatos:
          é.formato: "Rampa.E"
          é.inclinação: "IAV"
          descrição: "Um tipo de escada concreta do projeto"

    - Indivíduo:
        nome: EscadaPpal
        classe: Escada.Curva
        Fatos:
          descrição: "Um tipo de escada conceitual"

    - Indivíduo:
        nome: EscadasInc
        classe: Escada.U
        Fatos:
          descrição: "Um tipo de escada conceitual"

    - Indivíduo:
        nome: Escada.Hall_01
        classe: Escada
        Fatos:
          é.dentro.de: "Proj_A"
          é.tipo: "EscadaPpal"
          descrição: "A escada do Hall"
          nome: "Escada do Hall"
          código: "ESC_01"
          categoria.revit: "[ OST_Stairs ]"
          classe.ifc: "[ IfcStair ]"
          código.abnt: "[ 3E.08.06.04 ]"

    - Indivíduo:
        nome: Escada.Inc_01
        classe: Escada
        Fatos:
          é.dentro.de: "Proj_A"
          é.tipo: "EscadasInc"
          descrição: "A escada de escape de incêndio"
          nome: "Escada de escape"
          código: "ESC_02"
          categoria.revit: "[ OST_Stairs ]"
          classe.ifc: "[ IfcStair ]"
          código.abnt: "[ 3E.08.06.04 ]"

    - Indivíduo:
        nome: Rampa.Ace_02
        classe: Rampa
        Fatos:
          é.dentro.de: "Proj_A"
          é.tipo: "Rampa.Padrão"
          descrição: "A rampa acessível do térreo"
          nome: "Rampa de acesso"
          código: "RAM_01"
          categoria.revit: "[ OST_Ramps ]"
          classe.ifc: "[ IfcRamp ]"
          código.abnt: "[ 3E.08.06.02 ]"
          inclinação.máxima: "5"
          inclinação.real: "5"
          largura.mínima: "1,2"
          largura.real: "1,2"

---
