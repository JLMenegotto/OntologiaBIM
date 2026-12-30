---
type: CT_Codigos
título: Arquivo de consulta do tema CT_Codigos
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:23:40
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:04:53"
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

    - Classe: Código
      Hierarquia:
        Niv1: Conceitos
        Niv2: Código.N1
        Niv3: Código.N2
        Niv4: Código.N3
      Definição:
        pt: "Código utilizado para identificação."
        es: "Código usado para la identificación."
        en: "Code used for identification."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcSlab ]"

    - Classe: 100.Piso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Preliminar
      Definição:
        pt: "Piso definido em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Piso definido en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "Floor defined in the early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcSlab ]"

    - Classe: 100.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Preliminar
      Definição:
        pt: "Paredes definida em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Paredes definidas en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "Walls defined in early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"

    - Classe: 100.Divisória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Preliminar
      Definição:
        pt: "Divisória definida em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Tabique definido en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "A partition defined in the early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"

    - Classe: 100.Forro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Preliminar
      Definição:
        pt: "Forro definido em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Cielorraso definido en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "Ceiling defined in the early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Ceilings ]"
        classe.ifc: "[ IfcCovering ]"

    - Classe: 100.Porta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Preliminar
      Definição:
        pt: "Porta. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Puerta. Nivel de detalle, desarrollo o información 100."
        en: "Door. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: 100.Janela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Preliminar
      Definição:
        pt: "Janela. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Ventana. Nivel de detalle, desarrollo o información 100."
        en: "Window. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: 200.Piso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: AnteProjeto
      Definição:
        pt: "Piso definido em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Piso definido en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Floor defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcSlab ]"

    - Classe: 200.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: AnteProjeto
      Definição:
        pt: "Paredes definida em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Paredes definidas en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Walls defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"

    - Classe: 200.Divisória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: AnteProjeto
      Definição:
        pt: "Divisória definida em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Tabique definido en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Partition defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"

    - Classe: 200.Forro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: AnteProjeto
      Definição:
        pt: "Forro definido em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Cielorraso definido en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Ceiling defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Ceilings ]"
        classe.ifc: "[ IfcCovering ]"

    - Classe: 200.Porta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: AnteProjeto
      Definição:
        pt: "Porta. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Puerta. desarrollo o información 200."
        en: "Door. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: 200.Janela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: AnteProjeto
      Definição:
        pt: "Janela. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Ventana. Nivel de detalle, desarrollo o información 200."
        en: "Window. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Bloco.Principal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Volumetrias
      Definição:
        pt: "É a massa volumétrica do bloco principal do projeto."
        es: "Es la masa volumétrica del bloque principal del proyecto."
        en: "It is the volumetric mass of the main block of the project."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Bloco.Secundário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Volumetrias
      Definição:
        pt: "É a massa volumétrica do bloco secundário do projeto."
        es: "Es la masa volumétrica del bloque secundario del proyecto."
        en: "It is the volumetric mass of the secondary block of the project."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Bloco.Excêntrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos
        Niv4: Volumetrias
      Definição:
        pt: "É a massa volumétrica de um bloco excêntrico do bloco principal do projeto."
        es: "Es la masa volumétrica de un bloque excéntrico del bloque principal del proyecto."
        en: "It is the volumetric mass of an eccentric block of the main block of the project."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Volume.Formal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: forma da massa."
        es: "Masa: forma de la masa."
        en: "Dough: shape of the dough."
      Elementos:
        categoria.revit: "[ OST_MassForm ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Volume.Massas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: massa."
        es: "Masa: masa."
        en: "Dough: dough."
      Elementos:
        categoria.revit: "[ OST_Massing ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Zonas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: zonas."
        es: "Misa: zonas."
        en: "Mass: zones."
      Elementos:
        categoria.revit: "[ OST_MassZone ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Void
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: massa de substração."
        es: "Masa: masa que resta."
        en: "Mass: mass of subtraction."
      Elementos:
        categoria.revit: "[ OST_MassCutter ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Divisor.de.Face
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: divisor de faces."
        es: "Masa: separador de faces."
        en: "Mass: face divider."
      Elementos:
        categoria.revit: "[ OST_MassFaceSplitter ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Contorno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: contornos de corte."
        es: "Masa: corte de contornos."
        en: "Dough: cutting contours."
      Elementos:
        categoria.revit: "[ OST_MassingCutOutlines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: contornos de corte."
        es: "Masa: corte de contornos."
        en: "Dough: cutting contours."
      Elementos:
        categoria.revit: "[ OST_MassingProjectionOutlines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Plano.de.Laje
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: piso."
        es: "Masa: piso."
        en: "Dough: floor."
      Elementos:
        categoria.revit: "[ OST_MassFloor ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Planos.das.Lajes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: todos os pisos."
        es: "Misa: todos los pisos."
        en: "Mass: all floors."
      Elementos:
        categoria.revit: "[ OST_MassFloorsAll ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Envoltória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: parede externa."
        es: "Masa: pared externa."
        en: "Mass: external wall."
      Elementos:
        categoria.revit: "[ OST_MassExteriorWall ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Envoltória.Subsolos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: parede externa subsolos."
        es: "Masa: pared exterior del subsuelo."
        en: "Mass: external wall basements."
      Elementos:
        categoria.revit: "[ OST_MassExteriorWallUnderground ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachada.Envidraçada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: envidraçado."
        es: "Masa: ventanas de vidrio."
        en: "Dough: glazed."
      Elementos:
        categoria.revit: "[ OST_MassGlazing ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachadas.Envidraçadas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: todos os envidraçados."
        es: "Masa: todss las ventanas de vidrio."
        en: "Mass: all glazing."
      Elementos:
        categoria.revit: "[ OST_MassGlazingAll ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Paredes.Internas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: as paredes interiores."
        es: "Masa: paredes interiores."
        en: "Mass: the interior walls."
      Elementos:
        categoria.revit: "[ OST_MassInteriorWall ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Paredes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: todas as paredes."
        es: "Misa: todas las paredes."
        en: "Dough: all walls."
      Elementos:
        categoria.revit: "[ OST_MassWallsAll ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Aberturas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: aberturas."
        es: "Masa: aberturas."
        en: "Dough: openings."
      Elementos:
        categoria.revit: "[ OST_MassOpening ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Lajes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: lajes."
        es: "Masa: losas."
        en: "Mass: slabs."
      Elementos:
        categoria.revit: "[ OST_MassSlab ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Telhados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: telhados."
        es: "Masa: techos."
        en: "Dough: roofs."
      Elementos:
        categoria.revit: "[ OST_MassRoof ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Brises
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: brises."
        es: "Masa: para-soles."
        en: "Dough: brises."
      Elementos:
        categoria.revit: "[ OST_MassShade ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Claraboias
      Hierarquia:
        Niv1: Conceitos
        Niv2: Iniciais
        Niv3: Estudos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: claraboias."
        es: "Masa: claraboyas."
        en: "Dough: skylights."
      Elementos:
        categoria.revit: "[ OST_MassSkylights ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Andar.Cobertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar de cobertura do edifício."
        es: "Planta de la cubierta del edificio."
        en: "Floor of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Tipo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar tipo do edifício."
        es: "Planta típica del edificio."
        en: "Floor building type."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Customizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar único do edifício. Andares que não são típicos e são projetados sob medida."
        es: "Planta única del edificio. Plantas que no son típicas y están diseñadas a medida."
        en: "Single floor of the building. Floors that are not typical and are custom-designed."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Variável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar único do edifício. Andares que não são típicos."
        es: "Planta única del edificio. Plantas que no son típicas."
        en: "Single floor of the building. Floors that are not typical."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Palco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar único do edifício. Em prédios que tem salas de espetáculos é o andar que contem o palco ou tela de projeção."
        es: "Planta única del edificio. En los edificios que tienen salas de conciertos, es el piso integrado al palco o la pantalla de proyección."
        en: "Single floor of the building. In buildings that have concert halls, it is the floor that contains the stage or projection screen."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar único do edifício. Identifica o andar que se destaca por sua dupla altura ou alguma característica que o torna único."
        es: "Planta única del edificio. Identifica el suelo que destaca por su doble altura o alguna característica que lo haga único."
        en: "Single floor of the building. It identifies the floor that stands out for its double height or some characteristic that makes it unique."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Técnico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar técnico do edifício."
        es: "Planta técnica del edificio."
        en: "Technical floor of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Mezanino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar parcial mais baixo introduzido no pé-direito de um andar, com acesso apenas pelo interior do recinto."
        es: "Planta parcial inferior introducida a la altura del techo de una planta, con acceso solo desde el interior del recinto."
        en: "Lower partial floor introduced at the ceiling height of one floor, with access only from the interior of the enclosure."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar de acesso ao edifício."
        es: "Planta de acceso al edificio."
        en: "Access floor to the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Andar.Subsolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Andares
      Definição:
        pt: "Andar do subsolo do prédio."
        es: "Planta sótano del edificio."
        en: "Basement floor of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Plano.de.Bloco.Fundação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Planos.Fundações
      Definição:
        pt: "Plano horizontal dos blocos de fundação do edifício."
        es: "Plano horizontal de los bloques de cimentación del edificio."
        en: "Horizontal plane of the building's foundation blocks."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Plano.de.Estacas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Planos.Fundações
      Definição:
        pt: "Plano horizontal das estacas de fundação do edifício."
        es: "Plano horizontal de los pilotes de cimentación del edificio."
        en: "Horizontal plane of the foundation piles of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Gabarito.Freático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Gabaritos
      Definição:
        pt: "Gabarito que define o nível da camada superior da água subterrânea."
        es: "Plantilla que define el nivel de la capa superior de agua subterránea."
        en: "Template that defines the level of the upper layer of groundwater."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Gabarito.Subterrâneo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Gabaritos
      Definição:
        pt: "Gabarito de profundidade. Pode ser usado para definir a cota superior de um projeto subterrâneo, como linha de metrô ou instalações especiais urbanas. Usado como limite de penetração em profundidade."
        es: "Plantilla de profundidad. Se puede utilizar para establecer la elevación superior de un proyecto subterráneo, como una línea de metro o instalaciones urbanas especiales. Se utiliza como límite de penetración en profundidad."
        en: "Depth template. It can be used to set the upper elevation of an underground project, such as subway line or urban special installations. Used as a depth penetration limit."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Gabarito.Aéreo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Gabaritos
      Definição:
        pt: "Gabarito de altura permitida para realizar voos segurança com UAS (drones). Estabelecido pela ANAC (Agência Nacional de Aviação Civil). Especialmente em regiões próximas a aeroportos."
        es: "Plantilla de altura permitida para realizar vuelos seguros con UAS (drones). Establecido por ANAC (Agencia Nacional de Aviación Civil). Especialmente en regiones cercanas a los aeropuertos."
        en: "Height gauge allowed to perform safe flights with UAS (drones). Established by ANAC (National Civil Aviation Agency). Especially in regions close to airports."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Gabarito.Hídrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Gabaritos
      Definição:
        pt: "Gabarito que define o nível de um corpo de água natural como o mar ou níveis de crescentes máximas e mínimas de rios ou lagoas. Referência para projetos em zonas litorais ou alagáveis."
        es: "Plantilla que define el nivel de un cuerpo de agua natural como el mar o los niveles máximos y mínimos de elevación de ríos o lagunas. Referencia para proyectos en zonas costeras o inundables."
        en: "Gauge that defines the level of a natural body of water such as the sea or maximum and minimum rising levels of rivers or ponds. Reference for projects in coastal or floodable areas."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Gabarito.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Horizontais
        Niv4: Gabaritos
      Definição:
        pt: "Gabarito de altura máxima permitida para as edificações em cada área urbana. Estabelecido por leis municipais de uso e ocupação do solo. Não pode ser ultrapassado pelo projeto."
        es: "Plantilla de altura máxima permitida para edificios en cada área urbana. Establecido por las leyes municipales de uso y ocupación de la tierra. No puede ser superado por el proyecto."
        en: "Maximum height gauge allowed for buildings in each urban area. Established by municipal laws of land use and occupation. It cannot be overtaken by the project."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.01 ]"

    - Classe: Eixo.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Eixos.Estruturais
      Definição:
        pt: "Eixos de projeto usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño utilizados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Design axes used for column location, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGrid ]"

    - Classe: Eixo.Estrutural.Irregular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Eixos.Estruturais
      Definição:
        pt: "Eixos de projeto dispostos de modo irregular usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos irregularmente utilizados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Irregularly arranged design axes used for the location of columns, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridIRREGULAR ]"

    - Classe: Eixo.Estrutural.Radial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Eixos.Estruturais
      Definição:
        pt: "Eixos de projeto dispostos radialmente usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos radialmente utilizados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Radially arranged design axes used for location of columns, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridRADIAL ]"

    - Classe: Eixo.Estrutural.Retangular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Eixos.Estruturais
      Definição:
        pt: "Eixos de projeto dispostos de modo matricial regular usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos regularmente utilizados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Regularly arranged design axes used for column location, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridRECTANGULAR ]"

    - Classe: Eixo.Estrutural.Triangular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Eixos.Estruturais
      Definição:
        pt: "Eixos de projeto dispostos de modo inclinado ou triangular usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos de forma inclinada o triangular utilizados para localizar columnas, simetrías, cuerpos, etc."
        en: "Design axes arranged in an inclined or triangular manner used to locate columns, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridTRIANGULAR ]"

    - Classe: Fachada.Principal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.de.Projeto
      Definição:
        pt: "Elevação da fachada Principal do projeto. Relativo ao Norte do projeto de Revit."
        es: "Alzado de la fachada principal del proyecto. Relativo al Norte del proyecto de Revit."
        en: "Elevation of the main façade of the project. Relative to the North of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachada.Fundos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.de.Projeto
      Definição:
        pt: "Elevação da fachada dos fundos do projeto. Relativo ao Norte do projeto de Revit."
        es: "Alzado de la fachada posterior del proyecto. Relativo al Norte del proyecto de Revit."
        en: "Elevation of the project's back façade. Relative to the North of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachada.Lateral.Leste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.de.Projeto
      Definição:
        pt: "Elevação da fachada lateral direita do projeto. Relativo ao Norte do projeto de Revit."
        es: "Alzado de la fachada lateral derecha del proyecto. Relativo al Norte del proyecto de Revit."
        en: "Elevation of the right side façade of the project. Relative to the North of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachada.Lateral.Oeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.de.Projeto
      Definição:
        pt: "Elevação da fachada lateral esquerda do projeto. Relativo ao Norte do projeto de Revit."
        es: "Alzado de la fachada lateral izquierda del proyecto. Relativo al Norte del proyecto de Revit."
        en: "Elevation of the left side façade of the project. Relative to the North of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Símbolo.de.Vista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.de.Projeto
      Definição:
        pt: "Simbologia: marcador de vistas."
        es: "Simbología: marcador de vistas."
        en: "Symbology: marker of views."
      Elementos:
        categoria.revit: "[ OST_ElevationMarks ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Vista.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.Solares
      Definição:
        pt: "Elevação da fachada orientada ao Norte. Relativo ao Norte Verdadeiro ou solar do projeto de Revit."
        es: "Alzado de la fachada orientada al norte. En relación con el Norte Verdadero o solar del proyecto Revit."
        en: "Elevation of the façade oriented to the North. Relative to the True North or Solar of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Vista.Sul
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.Solares
      Definição:
        pt: "Elevação da fachada orientada ao Sul. Relativo ao Norte Verdadeiro ou solar do projeto de Revit."
        es: "Alzado de la fachada orientada al sur. En relación con el Norte Verdadero o solar del proyecto Revit."
        en: "Elevation of the façade oriented to the south. Relative to the True North or Solar of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Vista.Leste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.Solares
      Definição:
        pt: "Elevação da fachada orientada ao Leste. Relativo ao Norte Verdadeiro ou solar do projeto de Revit."
        es: "Alzado de la fachada orientada al Este. En relación con el Norte Verdadero o solar del proyecto Revit."
        en: "Elevation of the façade oriented to the East. Relative to the True North or Solar of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Vista.Oeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Planos.Verticais
        Niv4: Elevações.Solares
      Definição:
        pt: "Elevação da fachada orientada ao Oeste. Relativo ao Norte Verdadeiro ou solar do projeto de Revit."
        es: "Alzado de la fachada orientada al oeste. En relación con el Norte Verdadero o solar del proyecto Revit."
        en: "Elevation of the façade oriented to the west. Relative to the True North or Solar of the Revit project."
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Espaço.Externo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "O elemento espacial externo que define regiões externas no local da construção."
        es: "Elemento espacial externo que define las regiones externas en la obra."
        en: "The external spatial element that defines external regions at the construction site."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElement ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Espaço.Aéreo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "Espaço de ar externo ao redor do edifício."
        es: "Espacio aéreo exterior alrededor del edificio."
        en: "Outside air space around the building."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElementEXTERNAL ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Espaço.Construção.Vizinha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "Espaço ocupado por um prédio vizinho."
        es: "Espacio ocupado por un edificio vecino."
        en: "Space occupied by a neighboring building."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElementEXTERNAL_FIRE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Espaço.Espelho.Agua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "Volume externo coberto com água ao redor do edifício."
        es: "Volumen exterior cubierto de agua alrededor del edificio."
        en: "External volume covered with water around the building."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElementEXTERNAL_WATER ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Espaço.Exterior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "Espaço exterior a uma instalação."
        es: "Espacio exterior de una instalación."
        en: "Space outside a facility."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceEXTERNAL ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Estacionamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "Espaço dedicado para uso como vaga de estacionamento de veículos, incluindo acesso."
        es: "Espacio dedicado para su uso como plaza de aparcamiento de vehículos, incluido el acceso."
        en: "Dedicated space for use as a vehicle parking space, including access."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpacePARKING ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Área.Bruta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Areas
        Niv4: Exteriores
      Definição:
        pt: "Área bruta de piso - um tipo específico de espaço para cada pavimento de edificação."
        es: "Superficie bruta: un tipo específico de espacio para cada planta del edificio."
        en: "Gross floor area - a specific type of space for each building floor."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceGFA ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Laboratório.NB1
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Labs
      Definição:
        pt: "Laboratório Risco Biológico Baixo. Práticas básicas de microbiologia. Sem barreiras especiais."
        es: "Laboratorio de bajo riesgo biológico. Prácticas básicas de microbiología. Sin barreras especiales."
        en: "Low Biohazard Laboratory. Basic microbiology practices. No special barriers."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Laboratório.NB2
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Labs
      Definição:
        pt: "Laboratório Risco Biológico Moderado. Ambiente para barreiras primárias (EPIs, pia, descontaminação). Acesso restrito."
        es: "Laboratorio de riesgo biológico moderado. Utiliza barreras primarias (EPI, fregadero, descontaminación). Acceso restringido."
        en: "Laboratory Moderate Biological Risk. Environment for primary barriers (PPE, sink, decontamination). Restricted access."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Laboratório.NB3
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Labs
      Definição:
        pt: "Laboratório Risco Biológico Alto. Ambiente de contenção avançada (cabines de segurança, ventilação controlada, chuveiros de água). Acesso rigoroso."
        es: "Laboratorio de riesgo biológico alto. Ambiente de contención avanzado (cabinas de seguridad, ventilación controlada, duchas de agua). Acceso estricto."
        en: "High Biohazard Laboratory. Advanced containment environment (safety cabins, controlled ventilation, water showers). Strict access."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Laboratório.NB4
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Labs
      Definição:
        pt: "Laboratório Risco Biológico Muito Alto. Ambiente de máxima contenção (macacões com ar filtrado, chuveiro químico, zonas isoladas)."
        es: "Laboratorio de riesgo biológico altísimo. Ambiente de máxima contención (uniformes con aire filtrado, ducha química, zonas aisladas)."
        en: "Laboratory Very High Biohazard. Maximum containment environment (overalls with filtered air, chemical shower, isolated areas)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Salas.Acústicas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Salas.Especializadas
      Definição:
        pt: "Salas com tratamento acústico especializado. Ambiente de gravação, câmaras anecóicas, reverberantes, etc."
        es: "Salas con tratamiento acústico especializado. Salas de grabación, cámaras anecoicas, reverberantes, etc."
        en: "Rooms with specialized acoustic treatment. Recording environment, anechoic chambers, reverberants, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Salas.Grandes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Salas.Especializadas
      Definição:
        pt: "Grandes salas de teatro, cinema, etc."
        es: "Grandes salas de teatros, cines, etc."
        en: "Large theaters, cinemas, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Salas.Expositivas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Salas.Especializadas
      Definição:
        pt: "Salas de museus, exposições, etc."
        es: "Salas de museos, exposiciones, etc."
        en: "Museum halls, exhibitions, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Local.Esportivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Esportivos
      Definição:
        pt: "Ambientes com instalações para o esporte, etc."
        es: "Ambientes con instalaciones para deportes, etc."
        en: "Environments with facilities for sports, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Banheiro.Masculino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Banheiros
      Definição:
        pt: "Ambiente tipo sanitário masculino."
        es: "Ambiente tipo sanitario masculino."
        en: "Male toilet type environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Banheiro.Feminino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Banheiros
      Definição:
        pt: "Ambiente tipo sanitário feminino."
        es: "Ambiente tipo sanitario femenino."
        en: "Feminine toilet-type environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Banheiro.Acessível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Banheiros
      Definição:
        pt: "Ambiente tipo sanitário acessível para pessoas com necessidades especiais (PNE)."
        es: "Ambiente sanitario accesible para personas con necesidades especiales (PNE)."
        en: "Accessible sanitary environment for people with special needs (PNE)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Banheiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Banheiros
      Definição:
        pt: "Ambiente tipo sanitário indiferenciado."
        es: "Ambiente sanitario indiferenciado."
        en: "Undifferentiated sanitary environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Administrativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Administrativos
      Definição:
        pt: "Ambientes administrativos."
        es: "Ambiente administrativos."
        en: "Administrative environments."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.de.Produção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Administrativos
      Definição:
        pt: "Ambiente para produção como cozinhas de restaurantes, oficinas, etc."
        es: "Ambiente para producción como cocinas de restaurantes, talleres, etc."
        en: "Environment for production such as restaurant kitchens, workshops, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Administrativos
      Definição:
        pt: "Espaço dedicado à ancoragem das embarcações dentro de um porto ou área gerenciada."
        es: "Ambiente dedicado al fondeo de buques dentro de un puerto o zona gestionada."
        en: "Space dedicated to the anchoring of vessels within a port or managed area."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceBERTH ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Administrativos
      Definição:
        pt: "Espaço dentro de uma instalação."
        es: "Ambiente dentro de una instalación."
        en: "Space within a facility."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceINTERNAL ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Utilizável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Administrativos
      Definição:
        pt: "Qualquer espaço que não se insere em outra categoria."
        es: "Cualquier espacio que no pertenezca a otra categoría."
        en: "Any space that does not fall into another category."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Local.Social
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Residenciais
      Definição:
        pt: "Ambiente residencial social - Salas, Varandas, Espaços de recepção, etc."
        es: "Ambiente residencial social - Habitaciones, Balcones, Espacios de recepción, etc."
        en: "Social residential environment - Rooms, Balconies, Reception spaces, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Local.Intimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Residenciais
      Definição:
        pt: "Ambiente residencial íntimo - Quartos, Vestidores, etc."
        es: "Ambiente residencial íntimo - Dormitorios, vestidores, etc."
        en: "Intimate residential environment - Bedrooms, Dressing rooms, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Local.Higiene
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Residenciais
      Definição:
        pt: "Ambiente residencial de higiene - Banheiros, WC, etc."
        es: "Ambiente residencial de higiene - Baños, aseos, etc."
        en: "Residential hygienic environment - Bathrooms, toilets, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Local.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Residenciais
      Definição:
        pt: "Ambiente residencial de serviço - Areas, Cozinhas, etc."
        es: "Ambiente residencial de servicios - Lavaderos, Cocinas, etc."
        en: "Residential service environment - Areas, Kitchens, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Consulta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Hospitalares
      Definição:
        pt: "Ambiente hospitalar de consulta."
        es: "Ambiente de consulta hospitalaria."
        en: "Hospital consultation environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Quirúrgico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Hospitalares
      Definição:
        pt: "Ambiente hospitalar quirúrgico."
        es: "Ambiente hospitalario quirúrgico."
        en: "Surgical hospital environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Triagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Hospitalares
      Definição:
        pt: "Ambiente hospitalar de triagem."
        es: "Ambiente de triaje hospitalario."
        en: "Hospital triage environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Aula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Escolares
      Definição:
        pt: "Ambiente escolar tipo sala de aula geral."
        es: "Ambiente escolar para clases de temas generales."
        en: "School environment like a general classroom."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Aula.Arte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Escolares
      Definição:
        pt: "Ambiente escolar tipo sala de aula de artes (plásticas, música, etc.)."
        es: "Ambiente escolar tipo laboratorios para clases de arte (plástica, música, etc.)."
        en: "School environment like an art classroom (plastic, music, etc.)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Aula.Ciência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Escolares
      Definição:
        pt: "Ambiente escolar laboratórios de aulas de ciências."
        es: "Ambiente escolar tipo laboratorios para clases de ciencias."
        en: "School environment science class laboratories."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Sala.Aula.Informática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Escolares
      Definição:
        pt: "Ambiente escolar laboratórios de informática."
        es: "Ambiente escolar tipo laboratorios para clases de informática."
        en: "School environment, computer labs."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Bilheteria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Ambiente preparado para a venda de ingressos."
        es: "Entorno preparado para la venta de entradas."
        en: "Environment prepared for ticket sales."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Foyer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Hall de entrada, onde o público aguarda antes do espetáculo ou durante as pausas do espetáculo."
        es: "Hall de entrada, donde el público espera antes del espectáculo o durante los descansos del espectáculo."
        en: "Entrance hall, where the audience waits before the show or during breaks in the show."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Saída.de.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Ambiente de circulação obrigatório preparado para escape em caso de siniestro."
        es: "Entorno de conducción obligatorio preparado para escapar en caso de accidente."
        en: "Mandatory driving environment prepared for escape in the event of an accident."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Camarim
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Ambiente destinado à preparação dos artistas."
        es: "Entorno para la preparación de artistas."
        en: "Environment for the preparation of artists."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Proscênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Parte frontal do palco, próxima à plateia. Integra arquitetonicamente à cena cumprindo funções estéticas e acústicas, chamada também de boca de cena."
        es: "Frente al escenario, cerca de la audiencia. Se integra arquitectónicamente en la escena, cumpliendo funciones estéticas y acústicas, también llamada boca escénica."
        en: "Front of the stage, close to the audience. It integrates architecturally into the scene, fulfilling aesthetic and acoustic functions, also called the stage mouth."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Palco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaço exposto aos espectadores, onde os atores se apresentam. Pode ser elevado, plano, giratório, italiano, arena, entre outros formatos."
        es: "Espacio expuesto a los espectadores, donde actúan los actores. Puede ser elevado, plano, giratorio, italiano, arena, entre otros formatos."
        en: "Space exposed to spectators, where the actors perform. It can be elevated, flat, swivel, Italian, arena, among other formats."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Fundo.do.Palco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaço oculto e posterior ao palco, atrás da área de atuação dos artistas. Pode abrigar diversos elementos cenográficos, técnicos e funcionais à peça."
        es: "Espacio oculto y de vuelta al escenario, detrás del área de actuación de los artistas. Puede albergar varios elementos escenográficos, técnicos y funcionales a la pieza."
        en: "Hidden space and back to the stage, behind the artists' performance area. It can house several scenographic, technical and functional elements to the piece."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Coxia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaços laterais do palco, usados para a entrada e saída dos artistas."
        es: "Espacios laterales del escenario, utilizados para la entrada y salida de los artistas."
        en: "Side spaces of the stage, used for the entry and exit of the artists."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Foso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaço entre a plateia e o palco, normalmente abaixo do palco, para acomodar a orquestra durante um espetáculo musical ou de dança."
        es: "Espacio entre el público y el escenario, generalmente debajo del escenario, para acomodar a la orquesta durante una actuación musical o de danza."
        en: "Space between the audience and the stage, usually below the stage, to accommodate the orchestra during a musical or dance performance."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Plateia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaço no nível do palco, onde o público se acomoda com visão frontal ao palco."
        es: "Espacio a nivel del escenario, donde se sienta el público con vista al frente del escenario."
        en: "Space at stage level, where the audience sits with a view of the front of the stage."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Balção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaço integrado à plateia, mas em nível superior onde o público se acomoda com visão frontal do palco."
        es: "Espacio integrado al público, pero en un nivel superior donde el público se acomoda con una vista frontal del escenario."
        en: "Space integrated to the audience, but at an upper level where the audience is accommodated with a frontal view of the stage."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Camarote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaço integrado à sala de espetáculo, geralmente reservado e com melhor visibilidade e conforto."
        es: "Espacio integrado en la sala de conciertos, normalmente reservado y con mejor visibilidad y comodidad."
        en: "Space integrated into the concert hall, usually reserved and with better visibility and comfort."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Galeria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Ambientes
        Niv4: Teatrais
      Definição:
        pt: "Espaços superiores para acomodar o público com preços mais acessíveis."
        es: "Espacios superiores para acoger al público a precios más asequibles."
        en: "Superior spaces to accommodate the public at more affordable prices."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Apartamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Prediais
        Niv4: Autônomas
      Definição:
        pt: "Uma unidade residencial."
        es: "Um unidad residencial tipo departamento."
        en: "A residential unit."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Corpo.Edificado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Prediais
        Niv4: Autônomas
      Definição:
        pt: "Representa um corpo edificado que contem outras unidades autônomas."
        es: "Representa un cuerpo edificado que contiene otras unidades autónomas."
        en: "It represents a built body that contains other autonomous units."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Loft
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Prediais
        Niv4: Autônomas
      Definição:
        pt: "Uma unidade residencial."
        es: "Una unidad residencial."
        en: "A residential unit."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Órgão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Lógicas
        Niv4: Divisões
      Definição:
        pt: "Um Órgão da Administração Federal."
        es: "Um Órgani de la Administración Nacional."
        en: "An Organ of the Federal Administration."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Unidade.Acadêmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Lógicas
        Niv4: Divisões
      Definição:
        pt: "Uma divisão acadêmica como POLI, COPPE, IVIG, etc..."
        es: "Una división académica como POLI, COPPE, IVIG, etc."
        en: "An academic division such as POLI, COPPE, IVIG, etc..."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Disciplina.Acadêmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Lógicas
        Niv4: Divisões
      Definição:
        pt: "Uma divisão acadêmica como Engenharia Ambiental, Elétrica, etc..."
        es: "Una división académica como Ingeniería Ambiental, Eléctrica, etc."
        en: "An academic division like Environmental Engineering, Electrical, etc..."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Departamento.Acadêmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Lógicas
        Niv4: Divisões
      Definição:
        pt: "Um Departamento como DEG, DES, DRHIMA. etc..."
        es: "Un departamento como DEG, DES, DRHIMA. y así sucesivamente..."
        en: "A Department like DEG, DES, DRHIMA. etc..."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Programa.de.PósGraduação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Unidades.Lógicas
        Niv4: Divisões
      Definição:
        pt: "Um Programa de Pós Graduação como PEU, PEA, etc..."
        es: "Un programa de posgrado como PEU, PEA, etc."
        en: "A Graduate Program such as PEU, PEA, etc..."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.Espacial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.Construtivas
      Definição:
        pt: "Zona espacial é uma decomposição não hierárquica e potencialmente sobreposta do projeto sob alguma condição."
        es: "La zona espacial es una descomposición no jerárquica y potencialmente superpuesta del proyecto bajo alguna condición."
        en: "Spatial zone is a non-hierarchical and potentially overlapping decomposition of the project under some condition."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZone ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Construção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.Construtivas
      Definição:
        pt: "Zona espacial é usada para representar uma zona de construção para o processo de fabricação."
        es: "La zona espacial se utiliza para representar una zona de construcción para el proceso de fabricación."
        en: "Space zone is used to represent a construction zone for the manufacturing process."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneCONSTRUCTION ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Interferência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.Construtivas
      Definição:
        pt: "Zona espacial é usada para definir uma interferência entre ocorrências de Ifcspatialelement."
        es: "La zona espacial se utiliza para definir una interferencia entre las ocurrencias de Ifcspatialelement]."
        en: "Spatial zone is used to define an interference between occurrences of Ifcspatialelement."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneINTERFERENCE ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Ocupação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.Construtivas
      Definição:
        pt: "Zona espacial é usada para representar uma zona de ocupação particular."
        es: "La zona espacial se utiliza para representar una zona de ocupación determinada."
        en: "Spatial zone is used to represent a particular zone of occupation."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneOCCUPANCY ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Reserva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.Construtivas
      Definição:
        pt: "Zona espacial que representa algum tipo de reserva dentro do projeto para uso futuro."
        es: "Una zona espacial que representa algún tipo de reserva dentro de la extensión del proyecto."
        en: "A spatial zone that represents some type of reserve within the project for future use."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneRESERVATION ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Transporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.Construtivas
      Definição:
        pt: "Zona espacial é usada para representar uma área primariamente dedicada à circulação de pessoas ou veículos."
        es: "La zona espacial se utiliza para representar un área dedicada principalmente al movimiento de personas."
        en: "Spatial zone is used to represent an area primarily dedicated to the circulation of people or vehicles."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneTRANSPORT ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.de.Sistemas
      Definição:
        pt: "Zona espacial é usada para representar uma zona térmica com características homogêneas."
        es: "La zona espacial se utiliza para representar una zona térmica."
        en: "Space zone is used to represent a thermal zone with homogeneous characteristics."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneTHERMAL ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.de.Sistemas
      Definição:
        pt: "Zona espacial é usada para representar uma zona de iluminação; uma zona de luz natural."
        es: "La zona espacial se utiliza para representar una zona de iluminación; una zona de luz natural."
        en: "Spatial zone is used to represent a lighting zone; a natural light zone."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneLIGHTING ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.de.Sistemas
      Definição:
        pt: "Zona espacial é usada para representar uma zona de ventilação."
        es: "La zona espacial se utiliza para representar una zona de ventilación."
        en: "Spatial zone is used to represent a ventilation zone."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneVENTILATION ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Segurança.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.de.Segurança
      Definição:
        pt: "Zona espacial é usada para representar uma zona de segurança contra incêndios, ou compartimento."
        es: "La zona espacial se utiliza para representar una zona de seguridad contra incendios o compartimento."
        en: "Space zone is used to represent a fire safety zone, or compartment."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneFIRESAFETY ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.de.Segurança
      Definição:
        pt: "Zona espacial é usada para representar uma zona para planejamento de segurança e trabalho, acessos, etc."
        es: "La zona espacial se utiliza para representar una zona de seguridad y planificación del trabajo."
        en: "Spatial zone is used to represent a zone for planning safety and work, accesses, etc."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneSECURITY ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Zona.de.Biosegurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espaciais
        Niv3: Zonificação
        Niv4: Zonas.de.Segurança
      Definição:
        pt: "Zona espacial é usada para representar uma zona de biosegurança, normalmente onde a ventilação é crítica."
        es: "La zona espacial se utiliza para representar una zona de bioseguridad, donde las ventilaciones son críticas."
        en: "Space zone is used to represent a biosecurity zone, typically where ventilation is critical."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneVENTILATION ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Painel.Maciço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Painel pré-fabricado de concreto de alto desempenho maciço."
        es: "Panel sólido de hormigón prefabricado de alto rendimiento."
        en: "Solid high performance precast concrete panel."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Painel.Alveolar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Painel pré-fabricado de concreto protendido alveolar."
        es: "Panel prefabricado de hormigón pretensado en nido de abeja."
        en: "Precast honeycomb prestressed concrete panel."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Parede.CA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Paredes estruturais moldadas in loco de concreto armado. "
        es: "Muros estructurales moldeados in situ de hormigón armado."
        en: "Structural walls molded in situ of reinforced concrete."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Bloco.CCA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de concreto celular autoclavado (CCA). Isolamento térmico e acústico para paredes de vedação."
        es: "Bloques de hormigón celular autoclavado (CCA). Aislamiento térmico y acústico para paredes internas no portantes."
        en: "Autoclaved aerated concrete (CCA) blocks. Thermal and acoustic insulation for sealing walls."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Bloco.Concreto.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de concreto estrutural."
        es: "Bloques de hormigón portantes."
        en: "Structural concrete blocks."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Bloco.Concreto.Vedação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de concreto para vedação."
        es: "Bloques de hormigón para cerramientos."
        en: "Concrete blocks for sealing."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Bloco.Gesso.Maciço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de gesso maciço para paredes internas não portantes. Rapidez de execução e obtenção de parede limpa e lisa."
        es: "Bloques de yeso macizo para paredes internas no portantes. Rapidez de ejecución y obtención de una pared limpia y lisa."
        en: "Solid plaster blocks for non-load-bearing internal walls. Speed of execution and obtaining a clean and smooth wall."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Bloco.Gesso.Alveolar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de gesso vazado para paredes internas não portantes. Rapidez de execução e obtenção de parede limpa e lisa."
        es: "Bloques de yeso huecos para paredes internas no portantes. Rapidez de ejecución y obtención de una pared limpia y lisa."
        en: "Hollow plaster blocks for non-load-bearing internal walls. Speed of execution and obtaining a clean and smooth wall."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Tijolo.Comúm
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de tijolo cerâmico común. De acordo a Norma NBR 15270-1."
        es: "Bloques cerámicos común. Según la norma NBR 15270-1."
        en: "Communal Ceramic Brick Blocks According to NBR 15270-1 Standard."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Tijolo.Laminado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de tijolo cerâmico maciço para alvenarias aparentes."
        es: "Bloques cerámicos macizos para mampostería a la vista."
        en: "Solid ceramic brick blocks for exposed masonry."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Tijolo.Refratário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos cerâmicos refratários para fornos, lareiras ou exposição ao fogo."
        es: "Bloques cerámicos refractários para hornos, hogares o expuestos al fuego. "
        en: "Refractory ceramic blocks for ovens, fireplaces or exposure to fire."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Tijolo.Ecológico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de tijolo furado de solo-cimento prensado em prensa hidráulica, com encaixe vertical tipo macho e fêmea, dispensa argamassa de assentamento. Chamado 'Tijolito', foi desenvolvido pela Andrade Gutierrez e o prof. João B. Santos de Assis da PUC Minas."
        es: "Bloques de ladrillo perforados de suelo-cemento con encaje vertical tipo machihembrado, no necesita mortero de asentar. Llamado 'Tijolito', fue desarrollado por Andrade Gutierrez y el prof. João B. Santos de Assis de PUC Minas."
        en: "Blocks of perforated soil-cement brick pressed in hydraulic press, with vertical groove type tongue and groove, no laying mortar required. Called 'Tijolito', it was developed by Andrade Gutierrez and prof. João B. Santos de Assis from PUC Minas."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Bloco.Furado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Blocos de tijolo cerâmico furado e com ranhuras na superfícies. Também chamado tijolo baiano. De acordo a Norma NBR 15270-1."
        es: "Bloques de ladrillo cerámico perforados y ranurados en las superficies. También llamado ladrillo bahiano. Según la norma NBR 15270-1."
        en: "Ceramic brick blocks drilled and grooved on the surfaces. Also called Bahian brick. According to NBR 15270-1 Standard."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Canaleta.J
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Canaleta cerâmica J para construção de cintas e finalização da borda da laje."
        es: "Canaleta cerámica con forma de J."
        en: "Ceramic channel J for construction of straps and finishing the edge of the slab."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Canaleta.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Canaleta cerâmica U para construção de vergas e contravergas em aberturas de paredes."
        es: "Canaleta cerámica con forma de U."
        en: "Ceramic U channel for construction of lintels and counterlintels in wall openings."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Cobogô
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Bloco de tijolo vazado para fachadas ou interiores. Podem ser rústicos ou esmaltados. O nome 'Cobogó' refere-se aos seus criadores Coimbra, Boeckmann e de Góis."
        es: "Bloque de ladrillo hueco para fachadas ou interiores. Pueden ser rústicas o acristaladas. El nombre 'Cobogó' hace referencia a sus creadores Coimbra, Boeckmann y Góis."
        en: "Hollow brick block for facades or interiors. They can be rustic or glazed. The name 'Cobogó' refers to its creators Coimbra, Boeckmann and Góis."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Tijolo.Vidro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Estruturantes
        Niv4: Estruturantes
      Definição:
        pt: "Bloco de tijolo de vidro para fachadas ou interiores."
        es: "Bloques de vidrio para fachadas o interiores."
        en: "Glass brick block for facades or interiors."
      Elementos:
        categoria.revit: "[ OST_WallCoreLayer : OST_Parts ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Assentamento.De.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para assentamento de tijolos e blocos."
        es: "Mortero para la colocación de ladrillos y bloques."
        en: "Mortar for laying bricks and blocks."
      Elementos:
        categoria.revit: "[ OST_WallsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"

    - Classe: De.Parede.Colante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para colar peças cerámicas ou porcelanatos em paredes."
        es: "Mortero para pegar piezas cerámicas o porcelanatos en paredes."
        en: "Mortar to glue ceramic or porcelain tiles to walls."
      Elementos:
        categoria.revit: "[ OST_WallsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"

    - Classe: De.Parede.Polimérica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa polimérica para camadas de isolamento."
        es: "Mortero polimérico para capas aislantes."
        en: "Polymeric mortar for insulation layers."
      Elementos:
        categoria.revit: "[ OST_WallsInsulation : OST_Parts ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"

    - Classe: De.Parede.Baritada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa utilizada para proteção radiológica. Usar em paredes de salas de radioterapia, radiologia, medicina nuclear de centros de saúde."
        es: "Mortero utilizado para protección radiológica. Usar en paredes de salas de radioterapia, radiología, medicina nuclear de centros de salud."
        en: "Mortar used for radiological protection. Use on walls of radiotherapy, radiology, nuclear medicine rooms of health centers."
      Elementos:
        categoria.revit: "[ OST_WallsInsulation : OST_Parts ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"

    - Classe: De.Piso.Colante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para colar peças cerámicas ou porcelanatos em pisos."
        es: "Mortero para pegar piezas cerámicas o porcelanatos en pisos."
        en: "Mortar to glue ceramic or porcelain pieces on floors."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"

    - Classe: De.Piso.Polimérica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa polimérica para camadas de isolamento."
        es: "Mortero polimérico para capas aislantes de pisos."
        en: "Polymeric mortar for insulation layers."
      Elementos:
        categoria.revit: "[ OST_FloorsInsulation : OST_Parts ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"

    - Classe: De.Piso.Baritada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa utilizada para proteção radiológica. Usar em pisos de salas de radioterapia, radiologia, medicina nuclear de centros de saúde."
        es: "Mortero utilizado para protección radiológica. Usar en pisos de salas de radioterapia, radiología, medicina nuclear de centros de salud."
        en: "Mortar used for radiological protection. Use on floors of radiotherapy, radiology, nuclear medicine rooms of health centers."
      Elementos:
        categoria.revit: "[ OST_FloorsInsulation : OST_Parts ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"

    - Classe: Chapisco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para chapiscar paredes."
        es: "Mortero para salpicar paredes."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_WallsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"

    - Classe: Emboço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para de emboço regularizadora da superfície da parede."
        es: "Mortero para enlucir la superficie a regularizar las paredes."
        en: "Mortar for plastering the wall surface."
      Elementos:
        categoria.revit: "[ OST_WallsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"

    - Classe: Reboco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para reboco final da parede."
        es: "Mortero para enlucido final de las paredes."
        en: "Mortar for final plaster of the wall."
      Elementos:
        categoria.revit: "[ OST_WallsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"

    - Classe: Niveladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa para os contrapisos."
        es: "Mortero para los contrapisos."
        en: "Mortar for the subfloors."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"

    - Classe: Graute
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Argamassas
      Definição:
        pt: "Argamassa de grauteamento para preenchimento de cavidades em estruturas."
        es: "Mortero de rejuntado para el relleno de cavidades en estructuras."
        en: "Grouting mortar for filling cavities in structures."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"

    - Classe: Cola.Madeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Colas
      Definição:
        pt: "Adesivo especialmente formulado para madeiras."
        es: "Pegamento especialmente formulado para maderas."
        en: "Adhesive specially formulated for wood."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcFastener ]"

    - Classe: Cola.Metal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Colas
      Definição:
        pt: "Adesivo especialmente formulado para metais."
        es: "Pegamento especialmente formulado para metales."
        en: "Adhesive specially formulated for metals."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcFastener ]"

    - Classe: Cola.Textil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Colas
      Definição:
        pt: "Adesivo especialmente formulado para texteis."
        es: "Pegamento especialmente formulado para textiles."
        en: "Adhesive specially formulated for textiles."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcFastener ]"

    - Classe: Cola.Espuma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Colas
      Definição:
        pt: "Adesivo especialmente formulado para espumas."
        es: "Pegamento especialmente formulado para espumas."
        en: "Adhesive specially formulated for foams."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcFastener ]"

    - Classe: Cola.Louça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Colas
      Definição:
        pt: "Adesivo especialmente formulado para louças."
        es: "Pegamento especialmente formulado para porcelanas."
        en: "Adhesive specially formulated for dishes."
      Elementos:
        categoria.revit: "[ OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate : OST_Parts ]"
        classe.ifc: "[ IfcFastener ]"

    - Classe: Ar.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Cavidades
      Definição:
        pt: "Camada de cavidade de ar na parede para finalidade térmica."
        es: "Cámara de aire en la pared para finalidad térmica."
        en: "Air cavity layer on the wall for thermal purpose."
      Elementos:
        categoria.revit: "[ OST_WallsInsulation : OST_Parts ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"

    - Classe: Ar.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Cavidades
      Definição:
        pt: "Camada de cavidade de ar na parede para finalidade acústica."
        es: "Cámara de aire en la pared para finalidad acústica."
        en: "Air cavity layer on the wall for acoustic purpose."
      Elementos:
        categoria.revit: "[ OST_WallsInsulation : OST_Parts ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"

    - Classe: Manta.Piso.Acústico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Mantas
      Definição:
        pt: "Camada de membrana contínua tipo manta isolante acústica."
        es: "Manta aislante acústica tipo capa de membrana continua."
        en: "Continuous membrane layer type acoustic insulating blanket."
      Elementos:
        categoria.revit: "[ OST_FloorsMembrane : OST_Parts ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"

    - Classe: Manta.Piso.Hidrófugo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Mantas
      Definição:
        pt: "Camada de membrana contínua tipo manta isolante hidrófuga."
        es: "Manta aislante hidrófuga tipo capa de membrana continua."
        en: "Continuous membrane layer type water-repellent insulating blanket."
      Elementos:
        categoria.revit: "[ OST_FloorsMembrane : OST_Parts ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"

    - Classe: Manta.Piso.Térmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Internas
        Niv4: Mantas
      Definição:
        pt: "Camada de membrana contínua tipo manta isolante térmica."
        es: "Manta aislante térmica tipo capa de membrana continua."
        en: "Continuous membrane layer type thermal insulating blanket."
      Elementos:
        categoria.revit: "[ OST_FloorsMembrane : OST_Parts ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"

    - Classe: Piso.Tátil.Alerta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Acessíveis
      Definição:
        pt: "Camada de piso acessível tátil de alerta."
        es: "Capa de banda de rodadura accesible de alerta táctil."
        en: "Tactile alert accessible tread layer."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Tátil.Direcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Acessíveis
      Definição:
        pt: "Camada de piso acessível tátil de direção."
        es: "Capa de banda de rodadura accesible direccional táctil."
        en: "Tactile directional accessible tread layer."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Asfaltado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Resistentes
      Definição:
        pt: "Camada de piso de alta resistência asfaltado de alta resistência para tráfico veicular."
        es: "Capa de suelo asfáltico de alta resistencia para el tráfico rodado."
        en: "High resistance asphalt floor layer of high resistance for vehicular traffic."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Concretado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Resistentes
      Definição:
        pt: "Camada de piso de alta resistência concretado para tráfico veicular."
        es: "Capa de suelo hormigonado de alta resistencia para el tráfico rodado."
        en: "Layer of high-strength concreted floor for vehicular traffic."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Automotivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Resistentes
      Definição:
        pt: "Camada de piso de alta resistência de placas para suporte veicular."
        es: "Capa de piso de placa de alta resistencia para soporte de vehículos."
        en: "High strength plate floor layer for vehicle support."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Bloquete.Carro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Resistentes
      Definição:
        pt: "Camada de piso drenante de bloquetes de concreto de alta resistência para suporte veicular."
        es: "Capa de piso drenante de bloques de concreto de alta resistencia para soporte vehicular."
        en: "Draining floor layer of high-strength concrete blocks for vehicular support."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Intertravado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Drenantes
      Definição:
        pt: "Camada de piso intertravado para calçadas de pedestres."
        es: "Capa de piso entrelazada para aceras peatonales."
        en: "Interlocking floor layer for pedestrian sidewalks."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Fulget
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Drenantes
      Definição:
        pt: "Camada de piso drenante tipo fulget para jardins, piscinas e exteriores."
        es: "Capa de suelo drenante tipo fulget para jardines, piscinas y exteriores."
        en: "Fulget-type draining floor layer for gardens, swimming pools and outdoors."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Bloquete.Grama
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Drenantes
      Definição:
        pt: "Camada de piso drenante tipo bloquetes vazados para permitir o crescimento de grama entre as peças."
        es: "Capa de drenaje de piso tipo bloques huecos para permitir que el césped crezca entre las piezas."
        en: "Draining floor layer type hollow blocks to allow grass to grow between the pieces."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Cerâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso paginado em peças cerâmicas."
        es: "Capa de pavimento paginado en piezas cerámicas."
        en: "Layer of paginated flooring in ceramic pieces."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Porcelanato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso paginado em peças de porcelanato."
        es: "Capa de suelo paginado en gres porcelánico."
        en: "Layer of paginated floor in porcelain tiles."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Taco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso de taco de madeira."
        es: "Capa de suelo de parquet de madera."
        en: "Wooden parquet floor layer."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Vinílico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso vinílico."
        es: "Capa de suelo de vinilo."
        en: "Vinyl flooring layer."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Pedra.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso de pedra natural, tipo granitos, mármores, ardózias, etc."
        es: "Capa de pavimentos de piedra natural, como granitos, mármoles, pizarras, etc."
        en: "Layer of natural stone flooring, such as granites, marbles, slates, etc."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Pedra.Sintética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso de pedras sintéticas tipo Silestone, "
        es: "Capa de rodadura de piedra sintética tipo Silestone,"
        en: "Silestone type synthetic stone tread layer,"
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Elevado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso elevados para escritórios e datacenters."
        es: "Capa de piso elevado para oficinas y centros de datos."
        en: "Raised floor layer for offices and data centers."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Vidro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso de elementos translúcidos ou transparentes como bloques de vidros ou vidros especiais."
        es: "Capa de suelo de elementos translúcidos o transparentes como bloques de vidrio o vidrios especiales."
        en: "Floor layer of translucent or transparent elements such as glass blocks or special glass."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Gradil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Camada de piso de elemento gradil de aço carbono de alta resistência SAE 1045 e perfis estruturais."
        es: "Capa de suelo de elemento tipo reja de acero carbono de alta resistencia SAE 1045 y perfiles estructurales."
        en: "Floor layer of SAE 1045 high-strength carbon steel grating element and structural profiles."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Rodapé.Cerâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Rodapé para piso paginado em peças cerâmicas."
        es: "Zócalo paginado en piezas cerámicas."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"

    - Classe: Rodapé.Porcelanato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Rodapé para piso paginado em peças de porcelanato."
        es: "Zócalo paginado en gres porcelánico."
        en: "Skirting board for paginated floor in porcelain tiles."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"

    - Classe: Rodapé.Taco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Rodapé para piso de taco de madeira."
        es: "Zócalo de parquet de madera."
        en: "Baseboard for wooden parquet floor."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"

    - Classe: Rodapé.Vinílico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Rodapé para piso vinílico."
        es: "Zócalo de piso vinílico."
        en: "Baseboard for vinyl floor."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"

    - Classe: Rodapé.Pedra.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Rodapé para piso de pedra natural, tipo granitos, mármores, ardózias, etc."
        es: "Zócalo de piedra natural, como granitos, mármoles, pizarras, etc."
        en: "Skirting board for natural stone flooring, such as granites, marbles, slates, etc."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"

    - Classe: Rodapé.Pedra.Sintética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Rodapé para piso de pedras sintéticas tipo Silestone, "
        es: "Zócalo de piedra sintética tipo Silestone,"
        en: "Skirting board for synthetic stone floor type Silestone,"
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"

    - Classe: Parede.Cerâmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento de peças cerâmicas paginadas na parede."
        es: "Revestimiento de piezas cerámicas paginadas en la pared."
        en: "Coating of ceramic pieces paginated on the wall."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Porcelanato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento de peças de porcelanato paginados na parede."
        es: "Revestimiento de gres porcelánico paginada en la pared."
        en: "Coating of porcelain tiles paginated on the wall."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Azulejada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento formado por peças de azulejos para superfícies impermeáveis como banheiros ou cómodos hidráulicos."
        es: "Revestimiento formado por piezas de baldosas para superficies impermeables como baños o locales con instalaciones hidráulicas."
        en: "Coating formed by tile pieces for impermeable surfaces such as bathrooms or hydraulic rooms."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Hidráulica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento formado por peças de ladrilhos vítreos para superfícies impermeáveis como banheiros ou cómodos hidráulicos."
        es: "Revestimiento formado por piezas de baldosas vítreas para superficies impermeables como baños o locales con instalaciones hidráulicas."
        en: "Coating formed by pieces of vitreous tiles for impermeable surfaces such as bathrooms or hydraulic rooms."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Lambri
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento projetado com réguas de madeira, MDF, PVC, gesso ou material metálico. "
        es: "Revestimiento projetado con tablas finas de madera, MDF, PVC, yeso o material metálico."
        en: "Coating designed with wooden rulers, MDF, PVC, plaster or metallic material."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Emplacada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento projetado com placas com função decorativa, acústica, térmica, etc."
        es: "Revestimiento projetado con placas con función decorativa, acústica, térmica, etc."
        en: "Coating designed with plates with decorative, acoustic, thermal function, etc."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Painel projetado com função decorativa, acústica, térmica, etc."
        es: "Panel proyectado con parafunción decorativa, acústica, térmica, etc."
        en: "Panel designed with decorative, acoustic, thermal function, etc."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Alucobond
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento para paredes exteriores em sistemas ventilados ou diretamente aplicados. Alumínio composto (ACM) de alta resistência às intempéries, raios UV e corrosão. "
        es: "Revestimiento para paredes exteriores en sistemas ventilados o de aplicación directa. Aluminio compuesto (ACM) con alta resistencia a la intemperie, a los rayos UV y a la corrosión."
        en: "Coating for exterior walls in ventilated or directly applied systems. Composite aluminum (ACM) with high resistance to weathering, UV rays and corrosion."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Parede.Fachada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Paginadas
      Definição:
        pt: "Revestimento para fachada ventilada formado por peças com camada fotocatalítica que decompõe materiais orgânicos facilitando a sua remoção pela chuva (hidrofilicidade). "
        es: "Revestimiento para fachada ventilada formado por piezas con capa fotocatalítica que descompone materiales orgánicos facilitando su lavado con el agua de lluvia. (hidrofilicidade)."
        en: "Coating for ventilated façade formed by pieces with a photocatalytic layer that decomposes organic materials facilitating their removal by rain (hydrophilicity)."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"

    - Classe: Piso.Carpete
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Camada de piso de material têxtil tipo carpetes."
        es: "Capa de suelo de material textil como alfombras."
        en: "Floor layer of textile material such as carpets."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Cimentado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Camada de piso contínuos cimentados."
        es: "Capa de suelo cementado macizo."
        en: "Solid cemented floor layer."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Piso.Gramado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Camada de pisos verdes de grama natural ou artificial."
        es: "Capa de suelos verdes de césped natural o artificial."
        en: "Layer of green floors of natural or artificial grass."
      Elementos:
        categoria.revit: "[ OST_FloorsFinish1 : OST_FloorsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"

    - Classe: Pintura.Primer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Demãos de pintura de base usada para preparar a superfície da parede selando porosidades."
        es: "Capas de pintura base utilizadas para preparar la superficie de la pared sellando las porosidades."
        en: "Coats of base paint used to prepare the wall surface by sealing porosities."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCOPING ]"

    - Classe: Pintura.Proteção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Demãos de pintura de proteção anticorrosiva."
        es: "Capas de pintura de protección anticorrosión."
        en: "Coats of corrosion protection paint."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCOPING ]"

    - Classe: Pintura.Demão.1
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Demão 1 de pintura de finalização do revestimento, aplicar depois das demãos de primer."
        es: "Primeira mano de pintura, aplicar después de la capa de imprimación."
        en: "Coat 1 of finishing paint of the coating, apply after the primer coats."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCOPING ]"

    - Classe: Pintura.Demão.2
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Demão 2 de pintura de finalização do revestimento, aplicar depois da demão 1."
        es: "Segunda mano de pintura, aplicar después de la primera mano."
        en: "Coat 2 of paint finishing the coating, apply after coat 1."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCOPING ]"

    - Classe: Pintura.Demão.Final
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Contínuas
      Definição:
        pt: "Demão de finalização de pintura, aplicar depois da demão 1 ou 2 conforme necessidade."
        es: "Mano final de pintura, aplicar después de mano 1 o 2 según la necesidad."
        en: "Coat of paint finish, apply after coat 1 or 2 as needed."
      Elementos:
        categoria.revit: "[ OST_WallsFinish1 : OST_WallsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCOPING ]"

    - Classe: Gesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Lisas
      Definição:
        pt: "Forro de gesso aplicado sobre o teto."
        es: "Cielorraso con revestimiento de yeso aplicado."
        en: "Plaster ceiling applied over the ceiling."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Gesso.Emplacado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Lisas
      Definição:
        pt: "Forro em placas de gesso."
        es: "Cielorraso con revestimiento de placas de yeso."
        en: "Plasterboard lining."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Placa.EPS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Moduladas
      Definição:
        pt: "Forro modular leve de placas de Isopor."
        es: "Cielorraso modular ligero de placas de espuma de poliestireno."
        en: "Lightweight modular lining of Styrofoam plates."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Placa.Mineral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Externas
        Niv4: Moduladas
      Definição:
        pt: "Forro modular de placas de lás minerais bio-solúveis, argila, perlita e aglomerantes orgãnicos com bom desempenho acústico e resistência ao fogo."
        es: "Cielorraso modular de tableros de lana mineral biosoluble, arcilla, perlita y aglutinantes orgánicos con buen rendimiento acústico y resistencia al fuego."
        en: "Modular lining of bio-soluble mineral wool boards, clay, perlite and organic binders with good acoustic performance and fire resistance."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Placa.Espuma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico adesivado tipo placa de espuma acústica."
        es: "Cielorraso de espuma acústica adhesivada."
        en: "Adhesive acoustic ceiling type acoustic foam board."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Placa.3D
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico adesivado tipo placa com volumetrias 3D piramidais e formatos diversos para absorção sonora."
        es: "Cielorraso acústico de placas adhesivadas con volúmenes piramidales 3D y varias formas para la absorción del sonido."
        en: "Adhesive acoustic ceiling type plate with 3D pyramidal volumes and various shapes for sound absorption."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Placa.Shell
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico adesivado tipo placa com formatos diversos para absorção sonora."
        es: "Cielorraso acústico de placas adhesivadas con varias formas para absorción acústica."
        en: "Adhesive acoustic ceiling type plate with various shapes for sound absorption."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Baffle.Cilíndrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo baffle cilíndrico para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido con deflector cilíndrico para el control de la inteligibilidad acústica."
        en: "Cylindrical baffle suspended acoustic ceiling for acoustic intelligibility control."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Baffle.Linear
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo baffle linear para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido con deflector lineal para el control de la inteligibilidad acústica."
        en: "Linear baffle suspended acoustic ceiling for acoustic intelligibility control."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Nuvem.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo nuvem quadrada para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido tipo nube cuadrada para el control de la inteligibilidad acústica."
        en: "Suspended acoustic ceiling type square cloud for control of acoustic intelligibility."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Nuvem.Circular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo nuvem cilíndrica para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido tipo nube cilíndrica para el control de la inteligibilidad acústica."
        en: "Cylindrical cloud-type suspended acoustic ceiling for acoustic intelligibility control."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Nuvem.Geométrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Camadas.Acústicas
        Niv4: Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo nuvem com geometrias diversas para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido tipo nube con diferentes geometrías para controlar la inteligibilidad acústica."
        en: "Suspended cloud-type acoustic ceiling with different geometries to control acoustic intelligibility."
      Elementos:
        categoria.revit: "[ OST_CeilingsFinish1 : OST_CeilingsFinish2 : OST_Parts ]"
        classe.ifc: "[ IfcCoveringCEILING ]"

    - Classe: Placa.Eucatex
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa para divisória formada por miolo em colneia e chapas feitas a partir de fibras de eucalipto."
        es: "Lámina para tabique formada por núcleo de córnea y láminas de fibras de eucalipto."
        en: "Sheet for partition formed by core, honeycomb and sheets made from eucalyptus fibers."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Placa.Metálica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa para paredes exteriores em sistemas ventilados ou diretamente aplicados. Alumínio composto (ACM) de alta resistência às intempéries, raios UV e corrosão. "
        es: "Lámina para paredes exteriores en sistemas ventilados o de aplicación directa. Aluminio compuesto (ACM) con alta resistencia a la intemperie, a los rayos UV y a la corrosión."
        en: "Sheet for exterior walls in ventilated or directly applied systems. Composite aluminum (ACM) with high resistance to weathering, UV rays and corrosion."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Placa.Alumínio.Composto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa para paredes exteriores em sistemas ventilados ou diretamente aplicados. Alumínio composto (ACM) de alta resistência às intempéries, raios UV e corrosão. "
        es: "Lámina para paredes exteriores en sistemas ventilados o de aplicación directa. Aluminio compuesto (ACM) con alta resistencia a la intemperie, a los rayos UV y a la corrosión."
        en: "Sheet for exterior walls in ventilated or directly applied systems. Composite aluminum (ACM) with high resistance to weathering, UV rays and corrosion."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Placa.Laminada.TS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa de Laminado Estrutural TS (fórmica maciça) para divisórias sanitárias."
        es: "TS Lámina Laminada Estructural (formica maciza) para tabiques sanitarios."
        en: "TS Structural Laminate Sheet (solid formica) for sanitary partitions."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Placa.Cimentícia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa para paredes exteriores em sistemas ventilados ou diretamente aplicados. Produzida com núcleo de cimento Portland aditivado e faces recobertas por malha de fibra de vidro."
        es: "Lámina para paredes exteriores en sistemas ventilados o de aplicación directa. Producido con núcleo de cemento Portland con aditivos y caras recubiertas por malla de fibra de vidrio."
        en: "Sheet for exterior walls in ventilated or directly applied systems. Produced with Portland cement core with additives and faces covered by fiberglass mesh."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Placa.Gesso.Acartonado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa de gesso acartonado para construções à seco."
        es: "Lámina de paneles de yeso para construcción en seco."
        en: "Drywall sheet for dry construction."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Placa.Pedra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Cegas
        Niv4: Placas
      Definição:
        pt: "Chapa de pedra mármore ou granito para divisórias sanitárias."
        es: "Lámina de piedra de mármol o granito para tabiques sanitarios."
        en: "Marble or granite stone sheet for sanitary partitions."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Temperado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro temperado."
        es: "Lámina de vidrio templado."
        en: "Tempered glass sheet."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Laminado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro laminado."
        es: "Lámina de vidrio laminado."
        en: "Laminated glass sheet."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Polarizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro polarizado. Altera a transparência pela passagem de voltagem. Vidro duplo laminado e com um filme LCD (Liquid Cristal Display) intermedio."
        es: "Lámina de vidrio polarizado. Cambia la transparencia al pasar voltaje. Doble vidrio laminado y con una película LCD (Liquid Crystal Display) intermedia."
        en: "Polarized glass sheet. Changes transparency by passing voltage. Double laminated glass and with an intermediate LCD (Liquid Crystal Display) film."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Low.E
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro de baixa emissividad. Reflete raios UV melhorando a sua capacidade de resistência térmica."
        es: "Lámina de vidrio de baja emisividad. Refleja los rayos UV mejorando su capacidad de resistencia térmica."
        en: "Low emissividad glass sheet. It reflects UV rays improving its thermal resistance capacity."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Comúm
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro comúm."
        es: "Placa de vidrio común."
        en: "Common glass plate."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Plumbífero
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro plumbífero para proteção contra os raios X nocivos à saúde. Tem alta capacidade de blindar radiações ionizantes."
        es: "Lámina de vidrio de plomo para protección contra rayos X nocivos para la salud. Tiene una alta capacidad para proteger la radiación ionizante."
        en: "Lead glass sheet for protection against X-rays harmful to health. It has a high capacity to shield ionizing radiation."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Vidro.Serigrafado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Placas.Transparentes
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro Serigrafado que combina areas transparentes e opacas para o controle lumínico e solar."
        es: "Lámina de vidrio Serigrafado que combina areas transparentes y opacas para el control lumínico y solar."
        en: "Screen-printed glass sheet that combines transparent and opaque areas for light and solar control."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Guia.L
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Guias.de.Placas
        Niv4: Guias
      Definição:
        pt: "Perfil metálico de aço galvanizado Z 275 (275 g/m²). Espessura mínima de 0,50 mm, produzido de acordo à norma NBR 15217. Usado para reforçar cantos vivos de 90º."
        es: "Perfil metálico de acero galvanizado Z 275 (275 g/m²). Espesor mínimo de 0,50 mm, producido de acuerdo con la norma NBR 15217. Se utiliza para reforzar esquinas afiladas de 90º."
        en: "Z 275 galvanised steel metal profile (275 g/m²). Minimum thickness of 0.50 mm, produced in accordance with NBR 15217 standard. Used to reinforce 90º sharp corners."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Guia.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Guias.de.Placas
        Niv4: Guias
      Definição:
        pt: "Perfil metálico de aço galvanizado Z 275 (275 g/m²). Espessura mínima de 0,50 mm, produzido de acordo à norma NBR 15217. Usado para estruturar a divisória DryWall."
        es: "Perfil metálico de acero galvanizado Z 275 (275 g/m²). Espesor mínimo de 0,50 mm, producido de acuerdo con la norma NBR 15217. Se utiliza para estructurar la partición DryWall."
        en: "Z 275 galvanised steel metal profile (275 g/m²). Minimum thickness of 0.50 mm, produced in accordance with NBR 15217 standard. Used to structure the DryWall partition."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Guia.Montante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Guias.de.Placas
        Niv4: Guias
      Definição:
        pt: "Perfil metálico de aço galvanizado Z 275 (275 g/m²). Espessura mínima de 0,50 mm, produzido de acordo à norma NBR 15217. Usado para estruturar a divisória DryWall."
        es: "Perfil metálico de acero galvanizado Z 275 (275 g/m²). Espesor mínimo de 0,50 mm, producido de acuerdo con la norma NBR 15217. Se utiliza para estructurar la partición DryWall."
        en: "Z 275 galvanised steel metal profile (275 g/m²). Minimum thickness of 0.50 mm, produced in accordance with NBR 15217 standard. Used to structure the DryWall partition."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Parafuso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fixadores
      Definição:
        pt: "Parafuso de montagem para sistemas de divisórias e forros."
        es: "Tornillo de montaje para sistemas de tabiques y techos."
        en: "Mounting screw for partition and ceiling systems."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Bucha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fixadores
      Definição:
        pt: "Bucha."
        es: "Anclaje."
        en: "Bushing."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Fixador.Pinça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fixadores
      Definição:
        pt: "Fixador metálico tipo pinça."
        es: "Fijador metálico tipo pinza."
        en: "Metal clamp type clamp."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Fixador.Cantoneira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fixadores
      Definição:
        pt: "Fixador metálico tipo cantoneira."
        es: "Fijador metálico tipo esquina."
        en: "Metallic bracket type fixer."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Conector
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fixadores
      Definição:
        pt: "Conector metálico."
        es: "Conector metálico."
        en: "Metallic connector."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Puxador.Externo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Puxadores
      Definição:
        pt: "Puxador externo."
        es: "Pomo de abertura externo."
        en: "External handle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Puxador.Interno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Puxadores
      Definição:
        pt: "Puxador interno."
        es: "Pomo de abertura interno."
        en: "Internal puller."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Tipo.Gancho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Cabides
      Definição:
        pt: "Cabide tipo gancho."
        es: "Percha tipo gancho."
        en: "Hook type hanger."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Antifurto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Cabides
      Definição:
        pt: "Cabide antifurto."
        es: "Percha antirrobo."
        en: "Anti-theft hanger."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Multiponto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fechaduras
      Definição:
        pt: "Trava a porta em vários pontos simultaneamente. Muito usada em portas blindadas."
        es: "Trava la puerta en varios puntos simultaneamente. Muy usada en puertas blindadas."
        en: "Locks the door at several points simultaneously. Widely used in armored doors."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Biométrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fechaduras
      Definição:
        pt: "Usa biometria. Oferece alto nível de segurança e praticidade."
        es: "Usa biometría. Ofrece alto nivel de seguridad y practicidad."
        en: "Uses biometrics. It offers a high level of safety and practicality."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Cartão.Magnético
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fechaduras
      Definição:
        pt: "Usa cartão magnético."
        es: "Usa tarjeta magnética."
        en: "Uses magnetic card."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Chave
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Fechaduras
      Definição:
        pt: "Usa chave como uma fechadura tradicional."
        es: "Usa llave como una cerradura tradicional."
        en: "Uses key like a traditional lock."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Alavanca.e.Trinco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Maçanetas
      Definição:
        pt: "Maçaneta tipo alavanca com trinco."
        es: "Picaporte tipo palanca con llave."
        en: "Lever type handle with latch."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Alavanca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Maçanetas
      Definição:
        pt: "Maçaneta tipo alavanca sem trinco."
        es: "Picaporte tipo palanca sin llave."
        en: "Lever type handle without latch."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Esférica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Maçanetas
      Definição:
        pt: "Maçaneta esférica."
        es: "Picaporte esférico."
        en: "Spherical handle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Saída.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Maçanetas
      Definição:
        pt: "Barra para portas de emergência."
        es: "Barra para portas de emergência."
        en: "Bar for emergency doors."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Barra.Reta.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em sanitários utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra de apoyo en sanitarios utilizada para promover la accesibilidad según la norma ABNT 9050."
        en: "Bar for support in toilets used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Barra.Chuveiro.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em box de chuveiros com trecho horizonta e vertical utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra de apoyo en cabinas de ducha con tramo horizontal y vertical utilizada para favorecer la accesibilidad según la norma ABNT 9050."
        en: "Support bar in shower boxes with horizontal and vertical section used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Barra.Cantonera.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em box sanitário para PNE em canto utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra de apoyo en box sanitario para PNE en esquina, utilizada para promover la accesibilidad según norma ABNT 9050."
        en: "Bar for support in sanitary box for PNE in corner used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Barra.Angular.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em sanitários com trecho horizontal e trecho inclinado utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra articulada de apoyo en sanitarios de tramo horizontal y tramo inclinado utilizada para favorecer la accesibilidad según la norma ABNT 9050."
        en: "Bar for support in toilets with horizontal section and inclined section used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Barra.Articulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio lateral em sanitários utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra articulada apoyo lateral en inodoros utilizada para promover la accesibilidad según la norma ABNT 9050."
        en: "Bar for lateral support in toilets used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Barra.Articulada.com.Coluna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio lateral com reforço vertical em sanitários utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra para apoyo lateral con refuerzo vertical en inodoros utilizada para favorecer la accesibilidad según la norma ABNT 9050."
        en: "Bar for lateral support with vertical reinforcement in toilets used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Automática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Composições
        Niv3: Acessórios
        Niv4: Dobradiças
      Definição:
        pt: "Dobradiças automáticas tipo “self-closing” em liga especial de alumínio."
        es: "Bisagras automáticas de cierre automático en aleación especial de aluminio."
        en: "Automatic self-closing hinges in special aluminium alloy."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"

    - Classe: Janela.Aberta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo vão aberto sem elementos. Pode-se criar uma família de janela que contenha apenas o elemento de abertura (Opening). "
        es: "Elemento de iluminación natural tipo abertura sin elementos. Se puede crear una familia de ventana que contenga apenas el elemento de abertura (Opening). "
        en: "Ventilation element and open-span lighting without elements. You can create a window family that contains only the Opening element."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela fixa."
        es: "Elemento de iluminación natural tipo Ventana fija."
        en: "Fixed window type ventilation and lighting element."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Batente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela de abrir."
        es: "Elemento de ventilación e iluminación natural tipo Ventana abatibles. Las hojas abren hacia dentro girando desde el marco vertical."
        en: "Ventilation and lighting element type Opener window."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Corrediça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela corrediça."
        es: "Elemento de ventilación e iluminación natural tipo Ventana corrediza. Las hojas corren horizontalmente."
        en: "Ventilation and lighting element type Sliding window."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Pivotante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela pivotante. Gira em torno de um eixo vertical deslocado do batente, com pinos fixados na parte superior e inferior da folha."
        es: "Elemento de ventilación e iluminación natural tipo Ventana pivotante. Gira sobre un eje vertical deslocado del marco, con pinos fijados en la parte superior e inferior de la hoja."
        en: "Ventilation and lighting element type Pivot window. It rotates around a vertical axis offset from the stop, with pins attached to the top and bottom of the sheet."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Guilhotina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela guilhotina."
        es: "Elemento de ventilación e iluminación natural tipo Ventana guillotina. Las hojas deslizan verticalmente."
        en: "Guillotine window type ventilation and lighting element."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.MaximAr
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela tipo Maxim-Ar. A folha inclina para o lado externo mediante braços articulados laterais."
        es: "Elemento de ventilación e iluminación natural tipo Ventana Maxim-Air. La hoja inclina para el lado externo mediante brazos articulados laterales."
        en: "Maxim-Air type Window type ventilation and lighting element. The leaf slopes outwards by means of lateral articulated arms."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Basculante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela basculante. A folha abre metade para o lado interior e metade para o exterior."
        es: "Elemento de ventilación e iluminación natural tipo Ventana basculante. La hoja articula desde el medio marco 50% hacia el lado interior y 50% hacia el exterior."
        en: "Ventilation and lighting element type Tilting window. The leaf opens half to the inside and half to the outside."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Oscilobatente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela oscilobatente inclina sua parte superior para o interior do ambiente. "
        es: "Elemento de ventilación e iluminación natural tipo Ventana oscilobatiente inclina su parte superior hacia adentro del ambiente. "
        en: "Ventilation and lighting element type Oscillobar window tilts its upper part to the interior of the room."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Telescópica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela com trilhos e guias que permitem a movimentação de duas ou mais folhas sobrepostas."
        es: "Elemento de ventilación e iluminación natural tipo Ventana con rieles y guías que permiten el movimiento de dos o más hojas superpuestas."
        en: "Window-type ventilation and lighting element with rails and guides that allow the movement of two or more overlapping leaves."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Veneziana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Janela veneziana tem aletas inclinadas que permitem a ventilação e um pouco de entrada de luz. Permitem arejamento constante."
        es: "Ventana veneciana tiene láminas inclinadas que permiten la ventilación y um poco de entrada de luz. Permitem aireación constante."
        en: "Venetian window has slanted fins that allow ventilation and a little light to enter. They allow constant aeration."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Janela.Integral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Lateral
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela integral."
        es: "Elemento de ventilación e iluminación natural tipo Ventana Integral de fachada."
        en: "Integral Window type ventilation and lighting element."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Claraboia.Cúpula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Superior
        Niv4: Claraboias
      Definição:
        pt: "Elemento de ventilação e iluminação posicionado na cobertura tipo cúpula."
        es: "Elemento de ventilación e iluminación posicionado en la cubierta tipo cúpula."
        en: "Ventilation and lighting element positioned on the dome-type roof."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindowLIGHTDOME ]"

    - Classe: Claraboia.Tubular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Superior
        Niv4: Claraboias
      Definição:
        pt: "Elemento de ventilação e iluminação posicionado na cobertura tipo túnel de luz."
        es: "Elemento de ventilación e iluminación posicionado en la cubierta tipo túnel de luz."
        en: "Ventilation and lighting element positioned on the light tunnel roof."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindowSKYLIGHT ]"

    - Classe: Claraboia.Piramidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Superior
        Niv4: Claraboias
      Definição:
        pt: "Elemento de ventilação e iluminação posicionado na cobertura tipo pirâmide."
        es: "Elemento de ventilación e iluminación posicionado en la cubierta tipo piramidal."
        en: "Ventilation and lighting element positioned on the pyramid-type roof."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindowSKYLIGHT ]"

    - Classe: Grelha.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Predial
        Niv4: Grelhas
      Definição:
        pt: "Elemento complementar de porta: Grelha fixa."
        es: "Elemento complementario para puertas: Rejilla de ventilación fija."
        en: "Complementary door element: Fixed grille."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Grelha.Removível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Predial
        Niv4: Grelhas
      Definição:
        pt: "Elemento complementar de porta: Grelha removível."
        es: "Elemento complementario para puertas: Rejilla de ventilación removible."
        en: "Complementary door element: Removable grille."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Visor.Fixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Predial
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor fixo."
        es: "Elemento complementario para puertas: Visor fijo."
        en: "Complementary door element: Fixed display."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Visor.Basculante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Predial
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor basculante."
        es: "Elemento complementario para puertas: Visor basculante."
        en: "Complementary door element: Tilting display."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Visor.Deslizante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Predial
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor deslizante."
        es: "Elemento complementario para puertas: Visor deslizante."
        en: "Complementary door element: Sliding display."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Visor.Blindado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Atmósfera.Predial
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor blindado para porta blindada."
        es: "Elemento complementario para puertas: Visor blindado para puerta blindada."
        en: "Complementary door element: Shielded sight glass for armored door."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Shaft.Inespecífico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Abertura inespecífica."
        es: "Abertura inespecífica."
        en: "Non-specific aperture."
      Elementos:
        categoria.revit: "[ OST_IOSOpening ]"
        classe.ifc: "[ IfcOpeningElement ]"

    - Classe: Shaft.Laje
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Abertura numa laje."
        es: "Abertura en uma losa."
        en: "Opening in a slab."
      Elementos:
        categoria.revit: "[ OST_IOSOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"

    - Classe: Shaft.Instalação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft para todas as instalações."
        es: "Pasaje vertical tipo shaft exclusivas para todas las instalaciones."
        en: "Vertical shaft passages for all installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"

    - Classe: Shaft.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações elétricas."
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones eléctricas."
        en: "Shaft-type vertical passages exclusive for electrical installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"

    - Classe: Shaft.Hidráulico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações hidráulicas."
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones hidráulicas."
        en: "Shaft-type vertical passages exclusively for hydraulic installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"

    - Classe: Shaft.AVAC
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações de AVAC"
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones de AVAC."
        en: "Shaft vertical passages unique to HVAC installations"
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"

    - Classe: Shaft.Lógico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Instalações
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações de rede de dados."
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones de rede de datos."
        en: "Unique shaft vertical passages for data network installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"

    - Classe: Porta.Vão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Abertura tipo portal sem porta, pode ser criada uma familia de porta sem elementos de folha e marco."
        es: "Abertura tipo portal sin porta. Puede ser criada una familia de puerta sin los elementos de hoja y marco."
        en: "Portal type opening without door, a door family can be created without leaf and frame elements."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Simples
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta simples."
        es: "Puerta simple."
        en: "Simple door."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Dupla
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta dupla. Sempre com as folhas do mesmo tamanho."
        es: "Puerta doble. Siempre con hojas de tamanhos iguales."
        en: "Double door. Always with the leaves of the same size."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Assimétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta dupla assimétrica. Por exemple uma folha de 40 cm e outra de 80 cm ."
        es: "Puerta doble asimétrica. Por ejemplo uma hoja de 40 cm y otra de 80 cm ."
        en: "Asymmetrical double door. For example, a 40 cm sheet and an 80 cm sheet."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Corta.Fogo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta corta fogo. Usadas em circulações verticais de escape."
        es: "Puerta cortafuegos. Usadas en circulaciones verticales de escape."
        en: "Fire door. Used in vertical exhaust circulations."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Veneziana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta veneziana tem aletas inclinadas que permitem a ventilação e um pouco de entrada de luz. Permitem arejamento constante."
        es: "Puerta veneciana tiene láminas inclinadas que permiten la ventilación y um poco de entrada de luz. Permitem aireación constante."
        en: "Venetian door has inclined fins that allow ventilation and a little light to enter. They allow constant aeration."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Corrediça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta corrediça."
        es: "Puerta corrediza."
        en: "Sliding door."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Pivotante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta pivotante. Gira em torno de um eixo vertical deslocado do batente, com pinos fixados na parte superior e inferior da folha."
        es: "Puerta pivotante. Gira sobre un eje vertical deslocado del marco, con pinos fijados en la parte superior e inferior de la hoja."
        en: "Pivot door. It rotates around a vertical axis offset from the stop, with pins attached to the top and bottom of the sheet."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Articulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta articulada. Também conhecida como camarão. A articulação é com dobradiças centrais."
        es: "Puerta plegable. También conocida como camarón. La articulación es con bisagras centrales en las hojas."
        en: "Hinged door. Also known as shrimp. The hinge is with central hinges."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Bandeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta bandeira."
        es: "Puerta com bandera superior."
        en: "Flag bearer."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Giratória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta Giratória."
        es: "Puerta giratoria."
        en: "Revolving Door."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Frigorífica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta frigorífica. Utilizadas em câmaras frias."
        es: "Puerta de frigorífica. Utilizadas en cámaras frigoríficas."
        en: "Refrigerator door. Used in cold chambers."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Biológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta Biológica. Utilizadas em laboratórios com controle biológico ou salas limpas."
        es: "Puerta biológica. Se utiliza en laboratorios con control biológico o salas blancas."
        en: "Biological Door. Used in laboratories with biological control or clean rooms."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Blindada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta Blindada. Utilizadas em sistemas de segurança ou com blindagem para raios X ou Gamma em ambientes hospitalares."
        es: "Puerta blindada. Se utiliza en sistemas de seguridad o con blindaje de rayos X o gamma en entornos hospitalarios."
        en: "Armored Door. Used in security systems or with X-ray or Gamma shielding in hospital environments."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Porta.Telescópica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Pessoas
        Niv4: Portas
      Definição:
        pt: "Porta com trilhos e guias que permitem a movimentação de duas ou mais folhas sobrepostas."
        es: "Puerta con rieles y guías que permiten el movimiento de dos o más hojas superpuestas."
        en: "Door with rails and guides that allow the movement of two or more overlapping leaves."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Portão.Garagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Veículos
        Niv4: Portões
      Definição:
        pt: "Portão de Garagem ou Estacionamento."
        es: "Portón de Garage o Estacionamiento."
        en: "Garage Gate or Parking Lot."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Portão.Seccional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Veículos
        Niv4: Portões
      Definição:
        pt: "Portão Seccional de Fábrica, Galpão industrial ou Estádio."
        es: "Portón Seccional de Fábrica, Galpón industrial o Estadio."
        en: "Factory Sectional Gate, Industrial Shed or Stadium."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Alçapão.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.Técnicas
        Niv4: Alçapões
      Definição:
        pt: "Abertura no teto que permite alcançar instalações elétricas, hidráulicas ou de climatização."
        es: "Abertura en el techo que permite acceder a instalaciones eléctricas, hidráulicas o de climatización."
        en: "Opening in the ceiling that allows electrical, hydraulic or air conditioning installations to be reached."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Alçapão.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.Técnicas
        Niv4: Alçapões
      Definição:
        pt: "Abertura no teto que permite alcançar uma saída adicional de escape."
        es: "Abertura en el techo que permite llegar a una salida de escape adicional."
        en: "Opening in the roof that allows an additional exhaust outlet to be reached."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: PassT.Farmacéutico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Produtos
        Niv4: PassThroughs
      Definição:
        pt: "Compartimento selado para passagem de objetos instalado entre duas salas (por exemplo, uma sala limpa e um laboratório)."
        es: "Compartimento sellado para pasar objetos instalado entre dos salas (por ejemplo, una sala limpia y un laboratorio)."
        en: "Sealed compartment for the passage of objects installed between two rooms (e.g., a clean room and a laboratory)."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: PassT.Biológico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Produtos
        Niv4: PassThroughs
      Definição:
        pt: "Compartimento selado para passagem de objetos instalado entre duas salas (por exemplo, uma sala limpa e um laboratório)."
        es: "Compartimento sellado para el paso de objetos instalado entre dos salas (por ejemplo, una sala limpia y un laboratorio)."
        en: "Sealed compartment for the passage of objects installed between two rooms (e.g., a clean room and a laboratory)."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: PassT.Alimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Aberturas
        Niv3: Passagens.de.Produtos
        Niv4: PassThroughs
      Definição:
        pt: "Abertura para passagem de alimentos entre uma cozinha industrial e um restaurante."
        es: "Apertura para que la comida pase entre una cocina industrial y un restaurante."
        en: "Opening for food to pass between an industrial kitchen and a restaurant."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Persiana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Persianas
      Definição:
        pt: "Elemento de sombreamento tipo Persiana com lâminas horizontais ajustáveis para admitir luz e ar."
        es: "Persiana enrollable con lamas horizontales orientables para admitir luz y aire."
        en: "Shutter-type shading element with adjustable horizontal slats to admit light and air."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcShadingDeviceJALOUSIE ]"

    - Classe: Persiana.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Persianas
      Definição:
        pt: "Elemento de sombreamento tipo persiana interna Horizontal."
        es: "Elemento de protección solar tipo persiana interna horizontal."
        en: "Horizontal internal louver-type shading element."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcShadingDeviceJALOUSIE ]"

    - Classe: Persiana.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Persianas
      Definição:
        pt: "Elemento de sombreamento tipo persiana interna Vertical."
        es: "Elemento de protección solar tipo persiana interna vertical."
        en: "Vertical internal louver type shading element."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcShadingDeviceJALOUSIE ]"

    - Classe: Marquise
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Marquises
      Definição:
        pt: "Elemento de sombreamento tipo Cobertura de lona ou outro material que se estende sobre uma porta, a partir do topo de uma janela."
        es: "Una cubierta de lona u otro material que se extiende sobre una puerta, desde la parte superior de una ventana."
        en: "Shading element type Covering of canvas or other material that extends over a door, from the top of a window."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceAWNING ]"

    - Classe: Brise.Retrátil.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas móveis para bloquear a radiação solar que incide verticalmente, como acontece no hemisfério Sul nas fachadas orientadas ao Norte."
        es: "Brise de lámina móvil para bloquear la radiación solar que incide verticalmente, como ocurre en el hemisferio sur en las fachadas orientadas al Norte."
        en: "Brise-type shading element of movable blades to block solar radiation that falls vertically, as happens in the Southern Hemisphere on north-facing facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Brise.Retratil.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas móveis para bloquear a radiação solar que incide lateralmente, como acontece no hemisfério Sul em fachadas orientadas ao Leste - Oeste."
        es: "Brise de lámina móvil para bloquear la radiación solar que incide lateralmente, como ocurre en el hemisferio sur en las fachadas orientadas Este-Oeste."
        en: "Brise-type shading element of movable blades to block solar radiation that falls laterally, as happens in the Southern Hemisphere on East-West oriented facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Brise.Fixo.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas fixas para bloquear a radiação solar que incide verticalmente, como acontece no hemisfério Sul nas fachadas orientadas ao Norte."
        es: "Brise de lámina fija bloquear la radiación solar que incide verticalmente, como ocurre en el hemisferio sur en las fachadas orientadas al Norte."
        en: "Brise-type shading element of fixed blades to block solar radiation that falls vertically, as happens in the Southern hemisphere on north-facing facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Brise.Fixo.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas fixas para bloquear a radiação solar que incide lateralmente, como acontece no hemisfério Sul em fachadas orientadas ao Leste - Oeste."
        es: "Brise de lámina fija para bloquear la radiación solar que incide lateralmente, como ocurre en el hemisferio sur en fachadas orientadas Este-Oeste."
        en: "Brise-like shading element of fixed blades to block solar radiation that falls laterally, as happens in the Southern Hemisphere on East-West oriented facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Brise.Perfurado.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de placas perfuradas fixas para bloquear a radiação solar que incide verticalmente, como acontece no hemisfério Sul nas fachadas orientadas ao Norte."
        es: "Brise con placas perforadas fijas para bloquear la radiación solar que incide verticalmente, como ocurre en el hemisferio sur en las fachadas orientadas al Norte."
        en: "Brise-type shading element of fixed perforated plates to block solar radiation that falls vertically, as happens in the Southern hemisphere on north-facing facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Brise.Perfurado.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de placas perfuradas fixas para bloquear a radiação solar que incide lateralmente, como acontece no hemisfério Sul em fachadas orientadas ao Leste - Oeste."
        es: "Brise con placas perforadas fijas para bloquear la radiación solar que incide lateralmente, como ocurre en el hemisferio sur en fachadas orientadas al Este - Oeste."
        en: "Brise-type shading element of fixed perforated plates to block solar radiation that falls laterally, as happens in the Southern Hemisphere on East-West oriented facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Brise.Veneziana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Radiação.Solar
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Dispositivo mecânico que limita a passagem de luz."
        es: "Dispositivo mecánico que limita el paso de la luz."
        en: "Shading element type Mechanical device that limits the passage of light."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"

    - Classe: Guardacorpo.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo da escada ou varandas."
        es: "Barandilla de escalera o balcones"
        en: "Stair railing or balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailing ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Escada.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo da escadas ou varandas projeção."
        es: "Barandilla de escalera o balcones de proyección"
        en: "Railing of the stairs or projection balconies."
      Elementos:
        categoria.revit: "[ OST_StairsRailingAboveCut ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Escada.Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo balaústre."
        es: "Balaustre de la barandilla"
        en: "Baluster railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingBaluster ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"

    - Classe: Guardacorpo.Escada.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Escadas
      Definição:
        pt: "Guardacorpo corrimão."
        es: "Pasamanos de la barandilla"
        en: "Handrail railing."
      Elementos:
        categoria.revit: "[ OST_StairsRailingRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas."
        es: "Guardacuerpos de escaleras, rampas e balcones."
        en: "Railings for stairs, ramps and balconies."
      Elementos:
        categoria.revit: "[ OST_Railings ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: balaústre."
        es: "Barandillas para escaleras, rampas y balcones: balaustre."
        en: "Railings for stairs, ramps and balconies: baluster."
      Elementos:
        categoria.revit: "[ OST_RailingBalusterRail ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"

    - Classe: Guardacorpo.Balaústre.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: balaústre."
        es: "Barandillas para escaleras, rampas y balcones: balaustre."
        en: "Railings for stairs, ramps and balconies: baluster."
      Elementos:
        categoria.revit: "[ OST_RailingBalusterRailCut ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"

    - Classe: Guardacorpo.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingHandRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Corrimão.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingHandRailAboveCut ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Trilho.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão superior."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos superiores."
        en: "Railings for stairs, ramps and balconies: upper handrails."
      Elementos:
        categoria.revit: "[ OST_RailingTopRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Trilho.Superior.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corte superior."
        es: "Barandillas para escaleras, rampas y balcones: corte superior."
        en: "Railings for stairs, ramps and balconies: top cut."
      Elementos:
        categoria.revit: "[ OST_RailingTopRailAboveCut ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Path.Extensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingRailPathExtensionLines ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Path
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingRailPathLines ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: suporte do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: soporte de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail support."
      Elementos:
        categoria.revit: "[ OST_RailingSupport ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Terminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: terminação do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: terminación de la barandilla."
        en: "Railings for stairs, ramps and balconies: termination of the handrail."
      Elementos:
        categoria.revit: "[ OST_RailingTermination ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Sistema
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: sistema de corrimão."
        es: "Barandillas para escaleras, rampas y balcones: sistema de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail system."
      Elementos:
        categoria.revit: "[ OST_RailingSystem ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Sistema.Balaústre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: sistema de balaústre."
        es: "Barandillas para escaleras, rampas y balcones: sistema de balaustres."
        en: "Railings for stairs, ramps and balconies: baluster system."
      Elementos:
        categoria.revit: "[ OST_RailingSystemBaluster ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"

    - Classe: Guardacorpo.Sistema.Corrimão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos."
        en: "Railings for stairs, ramps and balconies: handrails."
      Elementos:
        categoria.revit: "[ OST_RailingSystemHandRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Sistema.Corrimão.Grampo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: grampo do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: abrazadera de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail clamp."
      Elementos:
        categoria.revit: "[ OST_RailingSystemHandRailBracket ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Sistema.Ferragem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: acessório do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: accesorio de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail accessory."
      Elementos:
        categoria.revit: "[ OST_RailingSystemHardware ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Sistema.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: painel do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: panel de barandilla."
        en: "Railings for stairs, ramps and balconies: handrail panel."
      Elementos:
        categoria.revit: "[ OST_RailingSystemPanel ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Sistema.Poste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: poste do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: poste de pasamanos."
        en: "Railings for stairs, ramps and balconies: handrail post."
      Elementos:
        categoria.revit: "[ OST_RailingSystemPost ]"
        classe.ifc: "[ IfcRailingBALUSTRADE ]"

    - Classe: Guardacorpo.Sistema.Trilho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: trilho do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: barandilla de barandilla."
        en: "Railings for stairs, ramps and balconies: railing rail."
      Elementos:
        categoria.revit: "[ OST_RailingSystemRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Sistema.Trilho.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: corrimão superior."
        es: "Barandillas para escaleras, rampas y balcones: pasamanos superiores."
        en: "Railings for stairs, ramps and balconies: upper handrails."
      Elementos:
        categoria.revit: "[ OST_RailingSystemTopRail ]"
        classe.ifc: "[ IfcRailingHANDRAIL ]"

    - Classe: Guardacorpo.Sistema.Segmento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: segmento do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: segmento de barandilla."
        en: "Railings for stairs, ramps and balconies: handrail segment."
      Elementos:
        categoria.revit: "[ OST_RailingSystemSegment ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Sistema.Terminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: terminação do corrimão."
        es: "Barandillas para escaleras, rampas y balcones: terminación de la barandilla."
        en: "Railings for stairs, ramps and balconies: termination of the handrail."
      Elementos:
        categoria.revit: "[ OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Guardacorpo.Sistema.Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Quedas
        Niv4: Guardacorpos.Sistemas
      Definição:
        pt: "Guardacorpos de escadas, rampas e varandas: transição do corrimão."
        es: "Barandillas de escaleras, rampas y balcones: transición de la barandilla."
        en: "Railings of stairs, ramps and balconies: transition of the handrail."
      Elementos:
        categoria.revit: "[ OST_RailingSystemTransition ]"
        classe.ifc: "[ IfcRailing ]"

    - Classe: Alarme
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Dispositivo que sinaliza a existência de uma condição ou situação de perigo."
        es: "Dispositivo que señala la existencia de una condición o situación de peligro."
        en: "Device that signals the existence of a condition or situation of danger."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarm ]"

    - Classe: Alarme.Campainha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Alarme sonoro."
        es: "Alarma sonora."
        en: "Audible alarm."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmBELL ]"

    - Classe: Alarme.Campainha.Caixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Mecanismo de ativação de alarme no qual um vidro de proteção precisa ser quebrado para permitir que o botão seja apertado."
        es: "Mecanismo de activación de alarma en el que es necesario romper un cristal protector para permitir la pulsación del botón."
        en: "Alarm activation mechanism in which a protective glass needs to be broken to allow the button to be pressed."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmBREAKGLASSBUTTON ]"

    - Classe: Alarme.Lumínico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Alarme visual luminoso."
        es: "Alarma visual luminosa."
        en: "Visual light alarm."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmLIGHT ]"

    - Classe: Alarme.Caixa.Manual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Mecanismo de ativação de alarme no qual a ativação se dá por uma ação de puxamento."
        es: "Mecanismo de activación de alarma en el que la activación se produce mediante una acción de tracción."
        en: "Alarm activation mechanism in which activation occurs by a pulling action."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmMANUALPULLBOX ]"

    - Classe: Alarme.Ferroviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Contato elétrico colocado entre os trilhos (no caminho de quatro pés) para fornecer avisos no local da ferrovia."
        es: "Contacto eléctrico colocado entre las vías (en el camino de cuatro pies) para proporcionar advertencias en el sitio del ferrocarril."
        en: "Electrical contact placed between the tracks (on the four-foot path) to provide warnings at the railroad site."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmRAILWAYCROCODILE ]"

    - Classe: Alarme.Detonador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Dispositivo do tamanho de uma moeda que é usado como um sinal de alerta alto para treinar maquinistas."
        es: "Un dispositivo del tamaño de una moneda que se utiliza como señal de advertencia alta para entrenar a los conductores de trenes."
        en: "A coin-sized device that is used as a high warning signal to train train drivers."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmRAILWAYDETONATOR ]"

    - Classe: Alarme.Sirene
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Alarme sonoro produzido por uma sirene."
        es: "Alarma sonora producida por una sirena."
        en: "Audible alarm produced by a siren."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmSIREN ]"

    - Classe: Alarme.Apito
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Alarmes
      Definição:
        pt: "Alarme sonoro produzido por um apito."
        es: "Alarma sonora producida por un silbato."
        en: "Audible alarm produced by a whistle."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmWHISTLE ]"

    - Classe: Terminal.Combate.Fogo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Terminal de supressão de incêndio tem a finalidade de fornecer um fluido (gás ou líquido) que irá suprimir."
        es: "El terminal de extinción de incendios tiene el propósito de proporcionar un fluido (gas o líquido) que suprimirá."
        en: "Fire suppression terminal has the purpose of providing a fluid (gas or liquid) that will suppress."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminal ]"

    - Classe: Mangueira.Entrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Conexão de tubulação simétrico que une duas ou mais entradas num único tubo."
        es: "Conexión de tubería simétrica que une dos o más entradas en una sola tubería."
        en: "Symmetrical pipe connection that joins two or more inlets into a single pipe."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalBREECHINGINLET ]"

    - Classe: Mangueira.Carretel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Estrutura de suporte na qual uma mangueira pode ser enrolada."
        es: "Estructura de soporte en la que se puede enrollar una manguera."
        en: "Support structure on which a hose can be wound."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalHOSEREEL ]"

    - Classe: Mangueira.Canhão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Monitor de incêndio."
        es: "Monitor de incendios."
        en: "Fire monitor."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcFireSuppressionTerminalFIREMONITOR ]"

    - Classe: Hidrante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Dispositivo, instalado num tubo, através do qual um suprimento temporário de água pode ser fornecido."
        es: "Un dispositivo, instalado en una tubería, a través del cual se puede suministrar un suministro temporal de agua."
        en: "A device, installed in a pipe, through which a temporary supply of water can be supplied."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalFIREHYDRANT ]"

    - Classe: Sprinkler
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Dispositivo para aspergir água de um cano sob pressão sobre uma área."
        es: "Un dispositivo para rociar agua de una tubería bajo presión sobre un área."
        en: "A device for spraying water from a pipe under pressure over an area."
      Elementos:
        categoria.revit: "[ OST_Sprinklers ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER ]"

    - Classe: Sprinkler.Defletor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Incêndios
        Niv4: Dispositivos.Incêndio
      Definição:
        pt: "Dispositivo conectado a um aspersor para desviar o fluxo de água num padrão de propagação para cobrir o necessário."
        es: "Dispositivo conectado a un aspersor para desviar el flujo de agua en un patrón de propagación para cubrir lo que se necesita."
        en: "Device connected to a sprinkler to divert the flow of water in a propagation pattern to cover what is needed."
      Elementos:
        categoria.revit: "[ OST_Sprinklers ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLERDEFLECTOR ]"

    - Classe: Dispositivo.Proteção.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Anomalias.Elétricas
      Definição:
        pt: "Dispositivo de proteção interrompe um circuito elétrico quando uma corrente elétrica declarada."
        es: "El dispositivo de protección interrumpe un circuito eléctrico cuando se declara una corriente eléctrica."
        en: "Protection device interrupts an electrical circuit when an electric current declared."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDevice ]"

    - Classe: Unidade.Disparo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Anomalias.Elétricas
      Definição:
        pt: "Unidade de disparo de dispositivo de proteção interrompe um circuito elétrico numa unidade de interrupção separada."
        es: "La unidad de disparo del dispositivo de protección interrumpe un circuito eléctrico en una unidad de interrupción separada."
        en: "Protective device tripping unit interrupts an electrical circuit in a separate interrupting unit."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnit ]"

    - Classe: AntiArco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Anomalias.Elétricas
      Definição:
        pt: "Dispositivo anti-arco é um equipamento que impede o arco elétrico."
        es: "El dispositivo antiarco es un equipo que evita el arco eléctrico."
        en: "Anti-arc device is a piece of equipment that prevents electric arcing."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceANTI_ARCING_DEVICE ]"

    - Classe: Disjuntor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Sobrecargas
      Definição:
        pt: "Dispositivo de comutação mecânica capaz de fazer, transportar e interromper correntes sob circui normal."
        es: "Dispositivo mecánico de conmutación capaz de producir, transportar e interrumpir corrientes en circulación normal."
        en: "A mechanical switching device capable of making, transporting and interrupting currents under normal circulation."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceCIRCUITBREAKER ]"

    - Classe: Chave.de.Aterramento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Sobrecargas
      Definição:
        pt: "Dispositivo de segurança usado para abrir ou fechar um circuito quando não há corrente."
        es: "Un dispositivo de seguridad utilizado para abrir o cerrar un circuito cuando no hay corriente."
        en: "A safety device used to open or close a circuit when there is no current."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceEARTHINGSWITCH ]"

    - Classe: Seccionador.de.Fusível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Sobrecargas
      Definição:
        pt: "Dispositivo que abrirá eletricamente o circuito após um período de fluxo de corrente anormal e prolongado."
        es: "Un dispositivo que abrirá eléctricamente el circuito después de un período de flujo de corriente anormal y prolongado."
        en: "A device that will electrically open the circuit after a period of abnormal and prolonged current flow."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceFUSEDISCONNECTOR ]"

    - Classe: Disjuntor.Diferencial.Residual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Fugas
      Definição:
        pt: "Dispositivo que abre, fecha ou isola um circuito e tem proteção contra curto-circuito."
        es: "Un dispositivo que abre, cierra o aísla un circuito y tiene protección contra cortocircuitos."
        en: "A device that opens, closes, or isolates a circuit and has short-circuit protection."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceEARTHLEAKAGECIRCUITBREAKER ]"

    - Classe: Corrente.Residual.Disjuntor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Fugas
      Definição:
        pt: "Dispositivo que abre, fecha ou isola um circuito e tem proteção contra curto-circuito e sobrecarga."
        es: "Un dispositivo que abre, cierra o aísla un circuito y tiene protección contra cortocircuitos y sobrecargas."
        en: "A device that opens, closes, or isolates a circuit and has short-circuit and overload protection."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceRESIDUALCURRENTCIRCUITBREAKER ]"

    - Classe: Corrente.Residual.Interruptor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Fugas
      Definição:
        pt: "Dispositivo que abre, fecha ou isola um circuito e não tem proteção contra curto-circuito ou sobrecarga."
        es: "Un dispositivo que abre, cierra o aísla un circuito y no tiene protección contra cortocircuitos o sobrecargas."
        en: "A device that opens, closes, or isolates a circuit and has no protection against short circuit or overload."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceRESIDUALCURRENTSWITCH ]"

    - Classe: Corrente.Residual.Unidade.Disparo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Fugas
      Definição:
        pt: "Unidade de disparo ativada pela detecção de corrente residual."
        es: "Unidad de disparo activada por detección de corriente residual."
        en: "Trigger unit activated by residual current detection."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitRESIDUALCURRENT ]"

    - Classe: Espaçador.de.Faísca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Surtos
      Definição:
        pt: "Centelhador é um dispositivo usado para conectar um circuito à terra em caso de falha em circuitos energizados."
        es: "Un espacio de chispa es un dispositivo utilizado para conectar un circuito a tierra en caso de una falla en circuitos activos."
        en: "A spark gap is a device used to connect a circuit to earth in the event of a fault in live circuits."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceSPARKGAP ]"

    - Classe: Varistor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Surtos
      Definição:
        pt: "Dispositivo de proteção contra surtos de alta tensão."
        es: "Dispositivo de protección contra sobretensiones de alto voltaje."
        en: "High voltage surge protection device."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceVARISTOR ]"

    - Classe: Limitador.de.Tensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Surtos
      Definição:
        pt: "Limitador de voltagem é um equipamento que impede a sobrecarga de tensão."
        es: "El limitador de voltaje es un equipo que evita la sobrecarga de voltaje."
        en: "Voltage limiter is a piece of equipment that prevents voltage overload."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceVOLTAGELIMITER ]"

    - Classe: Unidade.de.Disparo.Eletromagnética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Sobrecorrentes
      Definição:
        pt: "Unidade de disparo ativada por ação eletromagnética."
        es: "Unidad de disparo activada por acción electromagnética."
        en: "Trigger unit activated by electromagnetic action."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitELECTROMAGNETIC ]"

    - Classe: Unidade.de.Disparo.Eletrônica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Sobrecorrentes
      Definição:
        pt: "Unidade de disparo ativada por ação eletrônica."
        es: "Unidad de disparo activada por acción electrónica."
        en: "Trigger unit activated by electronic action."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitELECTRONIC ]"

    - Classe: Unidade.de.Disparo.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Proteções
        Niv3: Contra.Falhas.Elétricas
        Niv4: Sobrecorrentes
      Definição:
        pt: "Unidade de disparo ativada por ação térmica."
        es: "Unidad de disparo activado térmicamente."
        en: "Thermal-activated trigger unit."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcProtectiveDeviceTrippingUnitTHERMAL ]"

    - Classe: Muro.Interno.Alto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Moldadas
      Definição:
        pt: "Muro interior alto moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared interior alto moldeado In Loco con encofrado en materiales moldeables."
        en: "High interior wall molded In Loco with formwork in moldable materials."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Muro.Interno.Baixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Moldadas
      Definição:
        pt: "Muro interior baixo moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared interior baja moldeada In Loco con moldes de moldeo moldeables."
        en: "Low interior wall moulded In Loco with mouldable moulding moulds."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Muro.Externo.Alto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Moldadas
      Definição:
        pt: "Muro exterior alto moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared exterior alta moldeada In Loco con moldes moldeables."
        en: "High exterior wall molded In Loco with moldable molds."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Muro.Externo.Baixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Moldadas
      Definição:
        pt: "Muro exterior baixo moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared exterior baja moldeada In Loco con moldes de moldeo moldeables."
        en: "Low exterior wall moulded In Loco with mouldable moulding moulds."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Parede.Interna.Alta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Assentadas
      Definição:
        pt: "Paredes interiores altas (piso-teto) levantadas pela sobreposição de elementos unitários como blocos ou tijolos."
        es: "Paredes altas interiores (piso-techo) levantadas con elementos unitarios superpuestos como bloques o ladrillos."
        en: "Tall interior walls (floor-ceiling) raised by overlapping unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Parede.Interna.Baixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Assentadas
      Definição:
        pt: "Paredes interiores baixas tipo mureta levantadas pela sobreposição de elementos unitários como blocos ou tijolos."
        es: "Paredes bajas interiores levantadas por elementos unitarios superpuestos como bloques o ladrillos."
        en: "Low wall-like interior walls raised by overlapping unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Parede.Externa.Alta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Assentadas
      Definição:
        pt: "Paredes exteriores altas tipo muro de divisa de elementos unitários como blocos ou tijolos."
        es: "Paredes exteriores altas tipo muro divisor de elementos unitarios como bloques o ladrillos."
        en: "High exterior walls like boundary wall of unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Parede.Externa.Baixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Paredes
        Niv4: Assentadas
      Definição:
        pt: "Paredes exteriores baixas tipo mureta levantadas pela sobreposição de elementos unitários como blocos ou tijolos."
        es: "Paredes exteriores bajas levantadas por la superposición de elementos unitarios como bloques o ladrillos."
        en: "Low wall-like exterior walls raised by the overlapping of unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Drywall
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória tipo DryWall."
        es: "Tabique tipo DryWall."
        en: "DryWall type partition."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Drywall.Acústico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória tipo DryWall reforçada com chapas acústicas e isolamento de lá de vidro."
        es: "Tabique tipo DryWall reforzado con chapas acústicas y aislamiento com lana de vidro. "
        en: "DryWall partition reinforced with acoustic sheets and glass wool insulation."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Vidro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória de vidro."
        es: "Tabique de vidrio."
        en: "Glass partition."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Gesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória de gesso."
        es: "Tabique de yeso."
        en: "Plaster partition."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Naval
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória leve tipo naval com placas de 1,20 x 2,10 m e espessura de 3,5 cm. "
        es: "Tabique leve tipo divisória naval de placas de 1,20 x 2,10 m y espesor de 3,5 cm. "
        en: "Light naval type partition with plates of 1.20 x 2.10 m and thickness of 3.5 cm."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Laminada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória de placas de laminado estrutural TS para boxes sanitários."
        es: "Tabique de placa de laminado estrutural TS para división de cabinas sanitarias."
        en: "TS structural laminate board partition for sanitary boxes."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Pedra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória de placas de granilite para boxes sanitários."
        es: "Tabique de placa de granilite para división de cabinas sanitarias."
        en: "Granilite plate divider for sanitary boxes."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória montada fixa acústica"
        es: "Tabique acústico fijo montado"
        en: "Acoustic fixed mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Cega
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória montada fixa cega"
        es: "Tabique ciego fijo montado"
        en: "Blind fixed mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Com.Visor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Fixas
      Definição:
        pt: "Divisória montada fixa com visor"
        es: "Tabique fijo montado con vidrio"
        en: "Fixed mounted partition with display"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Deslizante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Articuladas
      Definição:
        pt: "Divisória montada articulada deslizante"
        es: "Tabique deslizante montado con bisagras"
        en: "Sliding hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Retratil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Articuladas
      Definição:
        pt: "Divisória montada articulada retrátil"
        es: "Tabique montado con bisagras retráctil"
        en: "Retractable hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Sanfonada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Articuladas
      Definição:
        pt: "Divisória montada articulada sanfonada"
        es: "Tabique plegable montado con bisagras"
        en: "Folding hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Divisória.Pivotante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Vedações
        Niv3: Divisórias
        Niv4: Articuladas
      Definição:
        pt: "Divisória montada articulada pivotante"
        es: "Tabique pivotante montado con bisagras"
        en: "Pivoting hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Gradil.de.Barra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Gradeamentos
        Niv3: Delimitadores
        Niv4: Grades
      Definição:
        pt: "Gradil de barras chatas de aço estrutural de alta resistência. "
        es: "Rejas de barras planas de acero estructural de alta resistencia."
        en: "High strength structural steel flat bar grating."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems ]"
        classe.ifc: "[ IfcRailingFENCE ]"

    - Classe: Gradil.de.Arame
      Hierarquia:
        Niv1: Conceitos
        Niv2: Gradeamentos
        Niv3: Delimitadores
        Niv4: Grades
      Definição:
        pt: "Gradil aramado de aço galvanizado. "
        es: "Rejas de alambre de acero galvanizado."
        en: "Galvanized steel wire grating."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems ]"
        classe.ifc: "[ IfcRailingFENCE ]"

    - Classe: Bancada.Banheiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Bancadas
        Niv3: Bancadas.Apoio
        Niv4: Ban.Residenciais
      Definição:
        pt: "Bancada de apóio para equipamento sanitário."
        es: "Bancada de apoyo para equipos sanitarios."
        en: "Bench support for sanitary equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Bancada.Cozinha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Bancadas
        Niv3: Bancadas.Apoio
        Niv4: Ban.Residenciais
      Definição:
        pt: "Bancada de apóio para equipamento de cozinhas e copas."
        es: "Bancada de apoyo para equipos de cocina y despensa."
        en: "Support bench for kitchen and pantry equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Bancada.Bar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Bancadas
        Niv3: Bancadas.Apoio
        Niv4: Ban.Residenciais
      Definição:
        pt: "Bancada de apóio para equipamento de bares."
        es: "Bancada de apoyo para equipos de bares."
        en: "Bench support for bar equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Bancada.Laboratório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Bancadas
        Niv3: Bancadas.Apoio
        Niv4: Ban.Laboratoriais
      Definição:
        pt: "Bancada de apóio para equipamento de laboratório simples."
        es: "Bancada de apoyo para equipos de laboratorio simples."
        en: "Support bench for simple laboratory equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Bancada.Química
      Hierarquia:
        Niv1: Conceitos
        Niv2: Bancadas
        Niv3: Bancadas.Apoio
        Niv4: Ban.Laboratoriais
      Definição:
        pt: "Bancada de apóio para equipamento de laboratório de química que pode necessitar desagues e instalações especiais."
        es: "Bancada de apoyo para equipos de laboratorio de química que pueden requerir drenajes e instalaciones especiales."
        en: "Support bench for chemistry laboratory equipment that may require special drains and installations."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Bancada.Biológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Bancadas
        Niv3: Bancadas.Apoio
        Niv4: Ban.Laboratoriais
      Definição:
        pt: "Bancada de apóio para equipamento de laboratório biológico que pode necessitar instalações especiais."
        es: "Bancada de apoyo para equipos de laboratorio biológico que pueden requerir instalaciones especiales."
        en: "Support bench for biological laboratory equipment that may require special facilities."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Peça.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Terminal sanitário é um aparelho fixo ou terminal geralmente abastecido com água e usado para beber."
        es: "Terminal sanitario es un aparato fijo o terminal que generalmente se suministra con agua y se utiliza para beber."
        en: "Sanitary terminal is a fixed appliance or terminal usually supplied with water and used for drinking."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"

    - Classe: Banheira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho sanitário para imersão do corpo humano ou partes dele."
        es: "Aparatos sanitarios para la inmersión del cuerpo humano o partes del mismo."
        en: "Sanitary apparatus for immersion of the human body or parts of it."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalBATH ]"

    - Classe: Bebedouro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Terminal sanitário que fornece um jato de água de baixa pressão para uma finalidade específica."
        es: "Terminal sanitaria que proporciona un chorro de agua a baja presión para un fin específico."
        en: "Sanitary terminal that provides a low-pressure jet of water for a specific purpose."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalSANITARYFOUNTAIN ]"

    - Classe: Bidet
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de águas residuais para lavar os órgãos excretores enquanto está sentado montado na bacia sanitária."
        es: "Aparato de aguas residuales para enjuagar los órganos excretores mientras se está sentado, montado en el inodoro."
        en: "Wastewater apparatus for flushing excretory organs while seated mounted on the toilet."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalBIDET ]"

    - Classe: Chuveiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Instalação ou aparelho de águas residuais que emite um jato de água para lavar o corpo humano."
        es: "Una instalación o aparato de aguas residuales que emite un chorro de agua para lavar el cuerpo humano."
        en: "A wastewater facility or appliance that emits a jet of water to wash the human body."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalSHOWER ]"

    - Classe: Lavatório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de águas residuais para lavar as partes superiores do corpo."
        es: "Aparato de aguas residuales para lavar las partes superiores del cuerpo."
        en: "Wastewater apparatus for washing the upper parts of the body."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalWASHHANDBASIN ]"

    - Classe: Mictório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de solo que recebe a urina e a direciona para uma saída de resíduos."
        es: "Aparato de tierra que recibe la orina y la dirige a una salida de desechos."
        en: "Ground apparatus that receives urine and directs it to a waste outlet."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalURINAL ]"

    - Classe: Pia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de águas residuais para recebimento, retenção ou eliminação de aparelhos domésticos, culinários, laboratoriais."
        es: "Aparatos para aguas residuales para recibir, retener o eliminar aparatos domésticos, culinarios, de laboratorio."
        en: "Wastewater apparatus for receiving, retaining or disposing of domestic, culinary, laboratory appliances."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalSINK ]"

    - Classe: Vaso.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de solo para eliminação de excrementos."
        es: "Aparato de suelo para la eliminación de excrementos."
        en: "Soil apparatus for excrement disposal."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalTOILETPAN ]"

    - Classe: Vaso.Sanitário.Assento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Assento articulado obsoleto que se encaixa no topo de uma panela de vaso sanitário (wc)."
        es: "Asiento abatible obsoleto que se coloca encima de una bandeja de inodoro (inodoro)."
        en: "Obsolete hinged seat that fits on top of a toilet pan (toilet)."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalWCSEAT ]"

    - Classe: Vaso.Sanitário.Caixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Unidade de armazenamento de água conectada a um terminal sanitário equipado com um dispositivo, operado automaticamente."
        es: "Unidad de almacenamiento de agua conectada a una terminal sanitaria equipada con un dispositivo, operada automáticamente."
        en: "Water storage unit connected to a sanitary terminal equipped with a device, operated automatically."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalCISTERN ]"

    - Classe: Aquecedor.de.Ambiente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Climatização
        Niv4: Aquecedores
      Definição:
        pt: "Os aquecedores de ambiente utilizam uma combinação de radiação e/ou convecção natural."
        es: "Los calefactores utilizan una combinación de radiación natural y/o convección."
        en: "Space heaters use a combination of natural radiation and/or convection."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcSpaceHeater ]"

    - Classe: Aquecedor.Convector
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Climatização
        Niv4: Aquecedores
      Definição:
        pt: "Unidade de distribuição de calor que opera com ar circulado por gravidade."
        es: "Unidad de distribución de calor que funciona con aire circulado por gravedad."
        en: "Heat distribution unit that operates with air circulated by gravity."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcSpaceHeaterCONVECTOR ]"

    - Classe: Aquecedor.Radiação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Climatização
        Niv4: Aquecedores
      Definição:
        pt: "Unidade de distribuição de calor que opera com radiação térmica."
        es: "Unidad de distribución de calor que funciona con radiación térmica."
        en: "Heat distribution unit that operates with thermal radiation."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcSpaceHeaterRADIATOR ]"

    - Classe: Aparelho.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Geral
      Definição:
        pt: "Aparelho elétrico é um dispositivo destinado ao uso do consumidor que é alimentado por eletricidade."
        es: "El aparato eléctrico es un dispositivo destinado al uso del consumidor que funciona con electricidad."
        en: "Electrical appliance is a device intended for consumer use that is powered by electricity."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance  ]"

    - Classe: Aquecedor.Agua.Portátil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Geral
      Definição:
        pt: "Pequeno aparelho elétrico local para aquecimento de água."
        es: "Pequeño electrodoméstico local para calentar agua."
        en: "Small local electrical appliance for water heating."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance FREESTANDINGWATERHEATER ]"

    - Classe: Aquecedor.Portátil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Geral
      Definição:
        pt: "Aparelho elétrico que é usado ocasionalmente para fornecer calor."
        es: "Aparato eléctrico que se utiliza ocasionalmente para proporcionar calor."
        en: "Electrical appliance that is occasionally used to provide heat."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance FREESTANDINGELECTRICHEATER ]"

    - Classe: Bebedouro.Portátil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Geral
      Definição:
        pt: "Pequeno aparelho elétrico local para resfriamento de água."
        es: "Pequeño aparato eléctrico local para refrigeración por agua."
        en: "Small local electrical appliance for water cooling."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance FREESTANDINGWATERCOOLER ]"

    - Classe: Ventilador.Portátil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Geral
      Definição:
        pt: "Aparelho elétrico usado ocasionalmente para fornecer ventilação."
        es: "Aparato eléctrico utilizado ocasionalmente para proporcionar ventilación."
        en: "Electrical appliance occasionally used to provide ventilation."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance FREESTANDINGFAN ]"

    - Classe: Seca.Mãos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Geral
      Definição:
        pt: "Aparelho elétrico que tem como função principal secar as mãos."
        es: "Dispositivo eléctrico cuya función principal es secarse las manos."
        en: "Electrical device whose main function is to dry hands."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance HANDDRYER ]"

    - Classe: Fogão.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho elétrico que tem a função principal de cozinhar alimentos (incluindo forno, fogão, grelhador)."
        es: "Aparato eléctrico que tiene la función principal de cocinar alimentos (incluyendo horno, estufa, parrilla)."
        en: "Electrical appliance that has the main function of cooking food (including oven, stove, grill)."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance ELECTRICCOOKER ]"

    - Classe: Forno.Microondas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho elétrico que tem a função principal de cozinhar alimentos usando microondas."
        es: "Aparato eléctrico que tiene como función principal la cocción de alimentos mediante microondas."
        en: "Electrical appliance that has the main function of cooking food using microwave."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance MICROWAVE ]"

    - Classe: Freezer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho elétrico que tem como função principal armazenar alimentos em temperaturas abaixo do livre."
        es: "Dispositivo eléctrico cuya función principal es almacenar alimentos a temperaturas inferiores a la libre."
        en: "Electrical device whose main function is to store food at temperatures below free."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance FREEZER ]"

    - Classe: Geladeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho elétrico que combina as funções de um freezer e uma geladeira."
        es: "Electrodoméstico que combina las funciones de un congelador y un refrigerador."
        en: "Electrical appliance that combines the functions of a freezer and a refrigerator."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance FRIDGE_FREEZER ]"

    - Classe: LavaLouça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho que tem como função principal lavar louça."
        es: "Dispositivo cuya función principal es lavar los platos."
        en: "Device whose main function is to wash dishes."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance DISHWASHER ]"

    - Classe: Processador.Alimentos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho especializado usado em cozinhas comerciais, como uma batedeira."
        es: "Electrodoméstico especializado utilizado en cocinas comerciales, como una batidora de pie."
        en: "Specialized appliance used in commercial kitchens, such as a stand mixer."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance KITCHENMACHINE ]"

    - Classe: Refrigerador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Cozinha
      Definição:
        pt: "Aparelho elétrico que tem a função principal de armazenar alimentos em baixa temperatura."
        es: "Aparato eléctrico que tiene como función principal almacenar alimentos a baja temperatura."
        en: "Electrical appliance that has the main function of storing food at low temperature."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance REFRIGERATOR ]"

    - Classe: Lava.Roupa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Serviço
      Definição:
        pt: "Eletrodoméstico que tem como função primordial lavar roupa."
        es: "Aparato cuya función principal es lavar la ropa."
        en: "Appliance whose primary function is to wash clothes."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance WASHINGMACHINE ]"

    - Classe: Seca.Roupa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Serviço
      Definição:
        pt: "Aparelho elétrico que tem a função principal de secar roupas."
        es: "Dispositivo eléctrico que tiene como función principal el secado de la ropa."
        en: "Electrical device that has the main function of drying clothes."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance TUMBLEDRYER ]"

    - Classe: Fotocopiadora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Escritório
      Definição:
        pt: "Máquina que tem a função primária de reprodução de material impresso."
        es: "Máquina que tiene la función principal de reproducir material impreso."
        en: "Machine that has the primary function of reproducing printed material."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance PHOTOCOPIER ]"

    - Classe: Máquina.Venda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Elétricos
        Niv4: Eq.Escritório
      Definição:
        pt: "Aparelho que armazena e vende mercadorias, incluindo alimentos, bebidas, ingressos e mercadorias de vários tipos."
        es: "Aparato que almacena y vende bienes, incluyendo alimentos, bebidas, boletos y bienes de varios tipos."
        en: "Apparatus that stores and sells goods, including food, beverages, tickets, and goods of various kinds."
      Elementos:
        categoria.revit: "[ OST_ElectricalEquipment ]"
        classe.ifc: "[ IfcElectricAppliance VENDINGMACHINE ]"

    - Classe: Aparelho.AudioVisual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Aparelho audiovisual é um dispositivo que exibe, captura, transmite ou recebe áudio ou vídeo."
        es: "Un dispositivo audiovisual es un dispositivo que muestra, captura, transmite o recibe audio o vídeo."
        en: "An audio-visual device is a device that displays, captures, transmits, or receives audio or video."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance ]"

    - Classe: Amplificador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo que recebe um sinal de áudio e o amplifica para ser reproduzido por meio de alto-falantes."
        es: "Un dispositivo que recibe una señal de audio y la amplifica para ser reproducida a través de altavoces."
        en: "A device that receives an audio signal and amplifies it to be played through speakers."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance AMPLIFIER ]"

    - Classe: Câmera
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo que grava imagens, seja como uma fotografia estática ou como imagens em movimento."
        es: "Un dispositivo que graba imágenes, ya sea como una fotografía fija o como imágenes en movimiento."
        en: "A device that records images, either as a still photograph or as moving images."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance CAMERA ]"

    - Classe: Terminal.de.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Terminal de comunicação é um dispositivo de comunicação de áudio que geralmente é instalado ao longo do transporte."
        es: "El terminal de comunicación es un dispositivo de comunicación de audio que generalmente se instala a lo largo del transporte."
        en: "Communication terminal is an audio communication device that is usually installed along transportation."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance COMMUNICATIONTERMINAL ]"

    - Classe: Monitor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo eletrônico que representa informações em forma visual, como uma tela plana."
        es: "Un dispositivo electrónico que representa información en forma visual, como una pantalla plana."
        en: "An electronic device that represents information in visual form, such as a flat screen."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance DISPLAY ]"

    - Classe: Microfone
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Transdutor ou sensor acústico para elétrico que converte o som num sinal elétrico."
        es: "Transductor o sensor acústico a eléctrico que convierte el sonido en una señal eléctrica."
        en: "An acoustic-to-electrical transducer or sensor that converts sound into an electrical signal."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance MICROPHONE ]"

    - Classe: Reprodutor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo que reproduz conteúdo de áudio e/ou vídeo diretamente ou para outro dispositivo, possuindo mídia de armazenamento."
        es: "Un dispositivo que reproduce contenido de audio y/o video directamente o en otro dispositivo, con medios de almacenamiento."
        en: "A device that plays audio and/or video content directly or to another device, with storage media."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance PLAYER ]"

    - Classe: Projetor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Aparelho para projetar uma imagem numa tela."
        es: "Dispositivo para proyectar una imagen en una pantalla."
        en: "Device for projecting an image onto a screen."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance PROJECTOR ]"

    - Classe: Receptor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo que recebe sinais de áudio e/ou vídeo, comuta fontes e amplifica sinais para reprodução."
        es: "Dispositivo que recibe señales de audio y/o vídeo, cambia de fuente y amplifica las señales para su reproducción."
        en: "A device that receives audio and/or video signals, switches sources, and amplifies signals for playback."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance RECEIVER ]"

    - Classe: Equipo.de.Gravação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Equipamento de gravação é um dispositivo que grava chamadas telefônicas ou outros tipos de dados de áudio."
        es: "El equipo de grabación es un dispositivo que graba llamadas telefónicas u otros tipos de datos de audio."
        en: "Recording equipment is a device that records phone calls or other types of audio data."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance RECORDINGEQUIPMENT ]"

    - Classe: Alto-falante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Alto-falante, alto-falante ou sistema de alto-falantes."
        es: "Altavoz, altavoz o sistema de altavoces."
        en: "Speaker, speaker, or speaker system."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance SPEAKER ]"

    - Classe: Comutador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo que recebe sinais de áudio e/ou vídeo, alterna fontes e transmite sinais."
        es: "Un dispositivo que recibe señales de audio y/o video, cambia de fuente y transmite señales."
        en: "A device that receives audio and/or video signals, switches sources, and transmits signals."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance SWITCHER ]"

    - Classe: Telefone
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Dispositivo de telecomunicações usado para transmitir e receber som e, opcionalmente, vídeo."
        es: "Dispositivo de telecomunicaciones utilizado para transmitir y recibir sonido y, opcionalmente, vídeo."
        en: "A telecommunications device used to transmit and receive sound and, optionally, video."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance TELEPHONE ]"

    - Classe: Sintonizador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.AudioVisuais
        Niv4: Aparelho.Avi
      Definição:
        pt: "Receptor eletrônico que detecta, demodula e amplifica sinais transmitidos."
        es: "Receptor electrónico que detecta, demodula y amplifica las señales transmitidas."
        en: "Electronic receiver that detects, demodulates, and amplifies transmitted signals."
      Elementos:
        categoria.revit: "[ OST_AudioVisualDevices ]"
        classe.ifc: "[ IfcAudioVisualAppliance TUNER ]"

    - Classe: Dispositivo.Médico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo médico está ligado a sistema de tubulação médica e opera sobre gases medicinais."
        es: "El dispositivo médico está conectado al sistema de tuberías médicas y funciona con gases medicinales."
        en: "Medical device is connected to medical piping system and operates on medical gases."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDevice ]"

    - Classe: Ar.Medicinal.Estação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que proporciona ar médico purificado, composto por um compressor aéreo."
        es: "Dispositivo que proporciona aire medicinal purificado, compuesto por un compresor aéreo."
        en: "Device that provides purified medical air, consisting of an overhead compressor."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceAIRSTATION ]"

    - Classe: Ar.Medicinal.Alimentador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que alimenta um gerador de oxigênio, composto por um compressor de ar, linha de tratamento de ar."
        es: "Dispositivo que alimenta un generador de oxígeno, que consta de un compresor de aire, línea de tratamiento de aire."
        en: "Device that powers an oxygen generator, consisting of an air compressor, air handling line."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceFEEDAIRUNIT ]"

    - Classe: Vácuo.Medicinal.Estação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que fornece sucção, composto por uma bomba de vácuo e linha de filtração bacteriana."
        es: "Dispositivo que proporciona succión, compuesto por una bomba de vacío y una línea de filtración bacteriana."
        en: "Device that provides suction, consisting of a vacuum pump and bacterial filtration line."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceVACUUMSTATION ]"

    - Classe: Oxigênio.Gerador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que gera oxigênio do ar."
        es: "Un dispositivo que genera oxígeno a partir del aire."
        en: "A device that generates oxygen from the air."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceOXYGENGENERATOR ]"

    - Classe: Oxigênio.Usina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que combina uma unidade de ar de alimentação, gerador de oxigênio e backup de cilindros."
        es: "Dispositivo que combina una unidad de suministro de aire, un generador de oxígeno y cilindros de respaldo."
        en: "Device that combines a supply air unit, oxygen generator and backup cylinders."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceOXYGENPLANT ]"

    - Classe: Chamada.Enfermagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Hospitalares
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo para chamar à enfermagem."
        es: "Dispositivo para llamar a la enfermería."
        en: "Device to call nursing."
      Elementos:
        categoria.revit: "[ OST_NurseCallDevices ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"

    - Classe: Dispositivo.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Aparelho de comunicações transmite e recebe informações eletrônicas ou digitais como dados ou som."
        es: "El dispositivo de comunicación transmite y recibe información electrónica o digital, como datos o sonido."
        en: "Communications device transmits and receives electronic or digital information such as data or sound."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance ]"

    - Classe: Antena
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Transdutor projetado para transmitir ou receber ondas eletromagnéticas."
        es: "Transductor diseñado para transmitir o recibir ondas electromagnéticas."
        en: "Transducer designed to transmit or receive electromagnetic waves."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance ANTENNA ]"

    - Classe: Autômato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Dispositivo artificial de ação automática, cujo comportamento é governado de maneira gradual."
        es: "Dispositivo artificial de acción automática, cuyo comportamiento se rige gradualmente."
        en: "Artificial device of automatic action, whose behavior is governed gradually."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance AUTOMATON ]"

    - Classe: Computador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Computador de mesa, portátil, 'tablet' ou outro tipo de computador que pode ser movido de um lugar."
        es: "Computadora de escritorio, portátil, tableta u otro tipo de computadora que se pueda mover de un solo lugar."
        en: "Desktop computer, laptop, tablet or other type of computer that can be moved from one place."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance COMPUTER ]"

    - Classe: Fax
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Máquina que tem a função principal de transmitir uma cópia fac-símile de material impresso."
        es: "Máquina que tiene como función principal transmitir una copia facsímil de material impreso."
        en: "Machine that has the main function of transmitting a facsimile copy of printed material."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance FAX ]"

    - Classe: Portal.de.Rede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Gateway conecta vários segmentoss de rede com diferentes protocolos em todas as camadas (camadas 1-7)."
        es: "La puerta de enlace conecta múltiples segmentos de red con diferentes protocolos en todas las capas (capas 1-7)."
        en: "Gateway connects multiple network segments with different protocols at all layers (layers 1-7)."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance GATEWAY ]"

    - Classe: Periférico.Inteligente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Periférico inteligente é um dispositivo que oferece uma variedade de recursos especializados."
        es: "El periférico inteligente es un dispositivo que ofrece una variedad de funciones especializadas."
        en: "Smart peripheral is a device that offers a variety of specialized features."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance INTELLIGENTPERIPHERAL ]"

    - Classe: Equipamento.Rede.IP
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Equipamento de rede ip é um dispositivo que fornece canal de transmissão de dados ip para subsistemas de telecomunicações."
        es: "El equipo de red IP es un dispositivo que proporciona un canal de transmisión de datos IP para subsistemas de telecomunicaciones."
        en: "IP network equipment is a device that provides IP data transmission channel for telecommunications subsystems."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance IPNETWORKEQUIPMENT ]"

    - Classe: Unidade.Eletrônica.de.Linhas.IDE
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "A unidade eletrônica de linha (leu) é a interface entre a baliza e o intertravamento na ferrovia."
        es: "La unidad de línea electrónica (leu) es la interfaz entre la baliza y el enclavamiento en el ferrocarril."
        en: "The electronic line unit (leu) is the interface between the beacon and the interlock on the railroad."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance LINESIDEELECTRONICUNIT ]"

    - Classe: Modem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Modem (de modulador-demodulador) é um dispositivo que modula um sinal de portadora analógica para codificar."
        es: "Un módem (modulador-demodulador) es un dispositivo que modula una señal portadora analógica para codificar."
        en: "A modem (modulator-demodulator) is a device that modulates an analog carrier signal to encode."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance MODEM ]"

    - Classe: Rede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Dispositivo de rede executa uma função dedicada, como proteção de firewall, filtragem de conteúdo."
        es: "El dispositivo de red realiza una función dedicada, como protección de firewall, filtrado de contenido."
        en: "Network device performs a dedicated function, such as firewall protection, content filtering."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance NETWORKAppliance ]"

    - Classe: Rede.Ponte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Ponte de rede conecta vários segmentoss de rede na camada de enlace de dados (camada 2) do modo osi."
        es: "El puente de red conecta múltiples segmentos de red en la capa de enlace de datos (capa 2) del modo OSI."
        en: "Network bridging connects multiple network segments at the data link layer (layer 2) of OSI mode."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance NETWORKBRIDGE ]"

    - Classe: Rede.Hub
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Hub de rede conecta vários segmentoss de rede na camada física (camada 1) do modelo osi."
        es: "Network Hub conecta varios segmentos de red en la capa física (capa 1) del modelo OSI."
        en: "Network Hub connects multiple network segments at the physical layer (layer 1) of the OSI model."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance NETWORKHUB ]"

    - Classe: Terminal.Linha.Óptica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Terminal de linha óptica é um ponto final do provedor de serviços de uma rede óptica passiva ou ativa."
        es: "El terminal de línea óptica es un punto final del proveedor de servicios de una red óptica pasiva o activa."
        en: "Optical line terminal is a service provider endpoint of a passive or active optical network."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance OPTICALLINETERMINAL ]"

    - Classe: Unidade.Rede.Óptica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Unidade de rede óptica é um tipo de equipamento de conexão de rede de transmissão óptica."
        es: "La unidad de red óptica es un tipo de equipo de conexión de red de transmisión óptica."
        en: "Optical network unit is a kind of optical transmission network connection equipment."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance OPTICALNETWORKUNIT ]"

    - Classe: Impressora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Máquina que tem a função principal de imprimir texto e/ou gráficos em papel ou outra mídia."
        es: "Máquina que tiene como función principal imprimir texto y/o gráficos en papel u otros soportes."
        en: "Machine that has the main function of printing text and/or graphics on paper or other media."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance PRINTER ]"

    - Classe: Central.de.Rádio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Centro de blocos de rádio é um dispositivo de computação especializado em ferrovias."
        es: "El centro de bloques de radio es un dispositivo informático especializado en ferrocarriles."
        en: "Radio block center is a computing device that specializes in railways."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance RADIOBLOCKCENTER ]"

    - Classe: Repetidor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Repetidor é um dispositivo eletrônico que recebe um sinal e o retransmite num nível mais alto."
        es: "Un repetidor es un dispositivo electrónico que recibe una señal y la transmite a un nivel superior."
        en: "A repeater is an electronic device that receives a signal and relays it at a higher level."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance REPEATER ]"

    - Classe: Roteador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Roteador é um dispositivo de rede cujo software e hardware são geralmente adaptados às tarefas de roteamento."
        es: "Un router es un dispositivo de red cuyo software y hardware suelen estar adaptados a las tareas de enrutamiento."
        en: "A router is a network device whose software and hardware are usually adapted to routing tasks."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance ROUTER ]"

    - Classe: Escaner
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Máquina que tem a função principal de digitalizar o conteúdo do material impresso e convertê-lo."
        es: "Máquina que tiene como función principal digitalizar el contenido del material impreso y convertirlo."
        en: "Machine that has the main function of digitizing the content of the printed material and converting it."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance SCANNER ]"

    - Classe: Telecomando
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Sistema de envio de comando para controlar e monitorar os interruptores e disjuntores ou sistemas diretamente."
        es: "Sistema de despacho de comandos para controlar y monitorear los interruptores y disyuntores o sistemas directamente."
        en: "Command dispatch system to control and monitor the switches and circuit breakers or systems directly."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance TELECOMMAND ]"

    - Classe: Central.Telefônica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Central telefônica é um dispositivo que garante o roteamento de chamadas telefônicas e comunicações."
        es: "La centralita es un dispositivo que garantiza el enrutamiento de las llamadas telefónicas y las comunicaciones."
        en: "Switchboard is a device that ensures the routing of phone calls and communications."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance TELEPHONYEXCHANGE ]"

    - Classe: Componente.Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Componente de transição é um dispositivo ativo menor que converte sinais elétricos em sinais ópticos."
        es: "El componente de transición es un dispositivo activo más pequeño que convierte las señales eléctricas en señales ópticas."
        en: "Transition component is a smaller active device that converts electrical signals into optical signals."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance TRANSITIONCOMPONENT ]"

    - Classe: Transponder
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Dispositivo de comunicação, monitoramento ou controle de recepção de sinal."
        es: "Un dispositivo para la comunicación, monitoreo o control de la recepción de señales."
        en: "A device for communication, monitoring or control of signal reception."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance TRANSPONDER ]"

    - Classe: Equipamento.de.Transporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Fixo
      Definição:
        pt: "Equipamento de transporte é um elemento de rede responsável por fornecer funcionalidade de transporte."
        es: "El equipo de transporte es un elemento de la red responsable de proporcionar la funcionalidad del transporte."
        en: "Transportation equipment is a network element responsible for providing transportation functionality."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ IfcCommunicationsAppliance TRANSPORTEQUIPMENT ]"

    - Classe: Dispositivo.Comunicação.Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Aparelho de telecomunicações móveis é um dispositivo que transmite, converte, amplifica ou recebe sinais."
        es: "Un dispositivo de telecomunicaciones móviles es un dispositivo que transmite, convierte, amplifica o recibe señales."
        en: "A mobile telecommunications device is a device that transmits, converts, amplifies, or receives signals."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance ]"

    - Classe: Ponto.de.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Ponto de acesso é um dispositivo que permite que dispositivos sem fio se conectem a uma rede com fio."
        es: "Un punto de acceso es un dispositivo que permite que los dispositivos inalámbricos se conecten a una red cableada."
        en: "An access point is a device that allows wireless devices to connect to a wired network."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance ACCESSPOINT ]"

    - Classe: Unidade.Banda.Base
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Unidade de banda base é um componente de uma estação transceptora de base distribuída."
        es: "Una unidad de banda base es un componente de una estación transceptora base distribuida."
        en: "A baseband unit is a component of a distributed base transceiver station."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance BASEBANDUNIT ]"

    - Classe: Base.Transceptora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Estação transceptora base (bts) é um componente de rede que atende a uma célula."
        es: "La estación transceptora base (BTS) es un componente de red que sirve a una celda."
        en: "Base transceiver station (bts) is a network component that serves a cell."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance BASETRANSCEIVE ]"

    - Classe: Nó.B.EUtran
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Nó e-utran b é um componente de rede lógica que serve a uma ou mais células e-utran."
        es: "El nodo E-utran b es un componente de red lógica que sirve a una o más células e-utran."
        en: "E-utran node b is a logical network component that serves one or more e-utran cells."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance E_UTRAN_NODE_B ]"

    - Classe: Gateway.Gprs.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "O nó de suporte gprs do gateway é um componente da rede principal gprs que estende o gsm."
        es: "El nodo de soporte gprs de puerta de enlace es un componente de la red central gprs que extiende gsm."
        en: "The gateway gprs support node is a component of the gprs core network that extends gsm."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance GATEWAY_GPRS_S ]"

    - Classe: Unidade.Master
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Unidade mestre é um componente de um repetidor para acoplar sinais de estação base."
        es: "Una unidad maestra es un componente de un repetidor para acoplar señales de estación base."
        en: "A master unit is a component of a repeater for coupling base station signals."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance MASTERUNIT ]"

    - Classe: Comutação.Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "O centro de comutação móvel (msc) constitui a interface entre o sistema de rádio e o sistema de comutação fixa."
        es: "El centro móvil de conmutación (MSC) es la interfaz entre el sistema radioeléctrico y el sistema de conmutación fijo."
        en: "The mobile switching centre (MSC) is the interface between the radio system and the fixed switching system."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance MOBILESWITCHIN ]"

    - Classe: Servidor.Msc
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "O servidor msc compreende principalmente as partes de controle de chamadas (CC) e controle de mobilidade de um comutador móvel."
        es: "El servidor msc comprende principalmente las partes de control de llamadas (CC) y control de movilidad de un conmutador móvil."
        en: "The msc server primarily comprises the call control (CC) and mobility control portions of a mobile switch."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance MSCSERVER ]"

    - Classe: Unidade.Controle.de.Pacotes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Unidade de controle de pacotes executa algumas das tarefas de processamento do controlador da estação base para pacotes."
        es: "La unidad de control de paquetes realiza algunas de las tareas de procesamiento del controlador de la estación base para paquetes."
        en: "Packet Control Unit performs some of the processing tasks of the base station controller for packets."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance PACKETCONTROLU ]"

    - Classe: Unidade.Remota.de.Rádio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Unidade de rádio remota é um componente de uma estação transceptora de base distribuída."
        es: "Una unidad de radio remota es un componente de una estación transceptora base distribuida."
        en: "A remote radio unit is a component of a distributed base transceiver station."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance REMOTERADIOUNI ]"

    - Classe: UnidadeRemota
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "Unidade remota é um dispositivo usado para amplificar o sinal de uma estação base."
        es: "La unidad remota es un dispositivo utilizado para amplificar la señal de una estación base."
        en: "Remote unit is a device used to amplify the signal of a base station."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance REMOTEUNIT ]"

    - Classe: Serviço.Suporte.Gprs
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "O nó de suporte gprs de serviço (sgsn) é um componente da rede principal gprs."
        es: "El nodo de soporte gprs de servicio (sgsn) es un componente de la red central gprs."
        en: "The service gprs support node (sgsn) is a component of the gprs core network."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance SERVICE_GPRS_S ]"

    - Classe: Serviço.Assinante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Eq.Telecom
        Niv4: Aparelho.Móvel
      Definição:
        pt: "É um banco de dados responsável pelo gerenciamento de assinantes móveis."
        es: "Es una base de datos encargada de gestionar los suscriptores móviles."
        en: "It is a database responsible for managing mobile subscribers."
      Elementos:
        categoria.revit: "[ OST_CommunicationDevices : OST_DataDevices : OST_TelephoneDevices ]"
        classe.ifc: "[ Mobile Telecommunications Appliance SUBSCRIBERSERV ]"

    - Classe: Motor.Térmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Térmicos
      Definição:
        pt: "Motor é um dispositivo que converte combustível em energia mecânica por meio da combustão."
        es: "El motor es un dispositivo que convierte el combustible en energía mecánica a través de la combustión."
        en: "Engine is a device that converts fuel into mechanical energy through combustion."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEngine ]"

    - Classe: Motor.de.Combustão.Externa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Térmicos
      Definição:
        pt: "Combustão é externa (vapor, lenha)."
        es: "La combustión es externa (vapor, leña)."
        en: "Combustion is external (steam, firewood)."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEngineEXTERNALCOMBUSTION ]"

    - Classe: Motor.de.Combustão.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Térmicos
      Definição:
        pt: "Combustão é interna (gasolina ou diesel)."
        es: "La combustión es interna (gasolina o diesel)."
        en: "Combustion is internal (gasoline or diesel)."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEngineINTERNALCOMBUSTION ]"

    - Classe: Motor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores
      Definição:
        pt: "Conexão de motor fornece os meios para conectar um motor como dispositivo de acionamento ao dispositivo acionado."
        es: "La conexión del motor proporciona los medios para conectar un motor como dispositivo de accionamiento al dispositivo accionado."
        en: "Motor connection provides the means to connect a motor as a drive device to the driven device."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnection ]"

    - Classe: Motor.de.Correia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores
      Definição:
        pt: "Conexão indireta feita por meio de um loop contínuo flexível e moldado."
        es: "Conexión indirecta realizada por medio de un bucle continuo flexible y moldeado."
        en: "Indirect connection made by means of a flexible and molded continuous loop."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnectionBELTDRIVE ]"

    - Classe: Motor.de.Acoplamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores
      Definição:
        pt: "Conexão indireta feita por meio da viscosidade de um fluido."
        es: "Conexión indirecta realizada a través de la viscosidad de un fluido."
        en: "Indirect connection made through the viscosity of a fluid."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnectionCOUPLING ]"

    - Classe: Motor.de.Acionamento.Direto 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores
      Definição:
        pt: "Conexão física direta feita entre o motor e o dispositivo acionado."
        es: "Conexión física directa entre el motor y el dispositivo accionado."
        en: "Direct physical connection made between the motor and the driven device."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcMotorConnectionDIRECTDRIVE ]"

    - Classe: Motor.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Elétricos
      Definição:
        pt: "Motor elétrico é um motor que é uma máquina para converter energia elétrica em energia mecânica."
        es: "El motor eléctrico es un motor que es una máquina para convertir la energía eléctrica en energía mecánica."
        en: "Electric motor is a motor that is a machine for converting electrical energy into mechanical energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricMotor ]"

    - Classe: Motor.de.Corrente.Contínua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Elétricos
      Definição:
        pt: "Motor que usa energia de corrente contínua (CC) gerada ou retificada."
        es: "Motor que utiliza energía de corriente continua (CC) generada o rectificada."
        en: "Motor that uses direct current (DC) power generated or rectified."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricMotorDC ]"

    - Classe: Motor.de.Indução
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Elétricos
      Definição:
        pt: "Motor de corrente alternada no qual o enrolamento primário num membro (geralmente o estator)."
        es: "Motor de corriente alterna en el que el devanado primario en un miembro (generalmente el estator)."
        en: "Alternating current motor in which the primary winding on a member (usually the stator)."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricMotorINDUCTION ]"

    - Classe: Motor.Polifásico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Elétricos
      Definição:
        pt: "Motor de indução bifásico ou trifásico no qual os enrolamentos, um para cada fase, são divididos uniformemente."
        es: "Motor de inducción bifásico o trifásico en el que los devanados, uno para cada fase, se dividen uniformemente."
        en: "Two-phase or three-phase induction motor in which the windings, one for each phase, are evenly divided."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricMotorPOLYPHASE ]"

    - Classe: Motor.Síncrono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Elétricos
      Definição:
        pt: "Motor que opera a uma velocidade constante até a carga total."
        es: "Motor que funciona a una velocidad constante hasta plena carga."
        en: "Motor that operates at a constant speed until full load."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricMotorSYNCHRONOUS ]"

    - Classe: Motor.Síncrono.de.Relutância
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Motores.Elétricos
      Definição:
        pt: "Motor síncrono com um design especial de rotor que alinha diretamente o rotor com o rotor rotativo."
        es: "Motor síncrono con un diseño de rotor especial que alinea directamente el rotor con el rotor giratorio."
        en: "Synchronous motor with a special rotor design that directly aligns the rotor with the rotating rotor."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricMotorRELUCTANCESYNCHRONOUS ]"

    - Classe: Bomba 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba é um dispositivo que transmite trabalho mecânico a fluidos ou lamas para movê-los através."
        es: "La bomba es un dispositivo que transmite el trabajo mecánico a los fluidos o lodos para moverlos a través de ellos."
        en: "Pump is a device that transmits mechanical work to fluids or sludge to move them through."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPump ]"

    - Classe: Bomba.Circuladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba de circulação é uma bomba genérica de baixa pressão e baixa capacidade."
        es: "La bomba de circulación es una bomba genérica de baja presión y baja capacidad."
        en: "Circulation pump is a generic low-pressure, low-capacity pump."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpCIRCULATOR ]"

    - Classe: Bomba.de.Sucção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba de sucção final, quando montada horizontalmente, tem uma única entrada horizontal no lado."
        es: "La bomba de succión axial, cuando se monta horizontalmente, tiene una sola entrada horizontal en el lateral."
        en: "End suction pump, when mounted horizontally, has a single horizontal inlet on the side."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpENDSUCTION ]"

    - Classe: Bomba.Bipartida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba bipartida, quando montada horizontalmente, tem uma entrada e uma saída de cada lado."
        es: "La bomba dividida, cuando se monta horizontalmente, tiene una entrada y una salida a cada lado."
        en: "Split pump, when mounted horizontally, has one inlet and outlet on each side."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpSPLITCASE ]"

    - Classe: Bomba.Submersível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba projetada para ser imersa num fluido, normalmente um tanque de coleta."
        es: "Una bomba diseñada para ser sumergida en un fluido, generalmente un tanque de recolección."
        en: "A pump designed to be immersed in a fluid, usually a collection tank."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpSUBMERSIBLEPUMP ]"

    - Classe: Bomba.de.Poço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba projetada para ficar em poços ou reservatórios para remoção de água acumulada."
        es: "Bomba diseñada para colocarse em pozos o reservatorios para eliminar agua acumulada."
        en: "Pump designed to stay in wells or reservoirs for removal of accumulated water."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpSUMPPUMP ]"

    - Classe: Bomba.Vertical.em.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba vertical em linha tem a bomba e o motor acoplados diretamente no corpo da bomba."
        es: "La bomba vertical en línea tiene la bomba y el motor acoplados directamente al cuerpo de la bomba."
        en: "In-line vertical pump has the pump and motor directly coupled to the pump body."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpVERTICALINLINE ]"

    - Classe: Bomba.de.Turbina.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Equipamentos
        Niv3: Força.Motriz
        Niv4: Bombas
      Definição:
        pt: "Bomba de turbina vertical tem um motor montado verticalmente na carcaça da bomba para; poço úmido."
        es: "La bomba de turbina vertical tiene un motor montado verticalmente en la carcasa de la bomba para; pozo húmedo."
        en: "Vertical turbine pump has a motor mounted vertically on the pump housing for; damp well."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPumpVERTICALTURBINE ]"

    - Classe: Móvel.Sistema
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Composta
      Definição:
        pt: "Móveis definem móveis completos, como mesa, escrivaninha, cadeira ou armário."
        es: "Muebles completos, como una mesa, un escritorio, una silla o un armario."
        en: "Furniture defines complete furniture, such as a table, desk, chair, or cabinet."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElement ]"

    - Classe: Móvel.Sistema.Elemento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Composta
      Definição:
        pt: "Elemento de mobiliário do sistema define componentes de móveis modulares que não são colocados diretamente."
        es: "El sistema de elementos de mobiliario define los componentes de los muebles modulares que no se colocan directamente."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElement ]"

    - Classe: Móvel.Sistema.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Composta
      Definição:
        pt: "Painel vertical usado para dividir espaços de trabalho."
        es: "Panel vertical utilizado para dividir espacios de trabajo."
        en: "Vertical panel used to divide workspaces."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElementPANEL ]"

    - Classe: Móvel.Sistema.Modulo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Composta
      Definição:
        pt: "Subrack é parte do gabinete técnico que é usado para armazenar e montar subunidades elétricas conectáveis."
        es: "Forma parte del armario técnico que se utiliza para almacenar y montar subunidades eléctricas enchufables."
        en: "Subrack is a part of the technical cabinet that is used to store and assemble pluggable electrical subunits."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElementSUBRACK ]"

    - Classe: Móvel.Sistema.Tampo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Composta
      Definição:
        pt: "Bancada da estação de trabalho."
        es: "Banco de trabajo de la estación de trabajo."
        en: "Workstation workbench."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElementWORKSURFACE ]"

    - Classe: Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis definem móveis completos, como mesa, escrivaninha, cadeira ou armário."
        es: "Los muebles definen muebles completos, como una mesa, un escritorio, una silla o un armario."
        en: "Furniture defines complete furniture, such as a table, desk, chair, or cabinet."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"

    - Classe: Cama.Solteirx
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama padrão de uma pessoa."
        es: "Cama estándar para una persona."
        en: "Standard one person bed."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Cama.Viuvx
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama larga para uma pessoa."
        es: "Cama grande para una persona."
        en: "Large bed for one person."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Cama.Casal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama padrão para casal."
        es: "Cama estándar para una pareja."
        en: "Standard bed for double."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Cama.Queen
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama ampla para casal."
        es: "Cama grande para una pareja."
        en: "Large bed for double."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Cama.King
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama muito ampla para casal."
        es: "Cama muy grande para una pareja."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Cadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para sentar uma única pessoa."
        es: "Mueble para sentar una persona."
        en: "Furniture to seat a single person."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureCHAIR ]"

    - Classe: Escribania
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis com bancada e gavetas opcionais para uma única pessoa."
        es: "Mueble con encimera y cajones opcionales para una sola persona."
        en: "Furniture with countertop and optional drawers for a single person."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureDESK ]"

    - Classe: Poltrona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para que se sente com conforto uma pessoa."
        es: "Mueble para que se siente confortablemente una persona."
        en: "Furniture so that a person sits comfortably."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"

    - Classe: Sofá.2.Lugares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para que se sentem com conforto duas pessoas."
        es: "Mueble para que se siente confortablemente dos personas."
        en: "Furniture so that two people sit comfortably."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"

    - Classe: Sofá.3.Lugares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para que se sentem com conforto três pessoas."
        es: "Mueble para que se siente confortablemente tres personas."
        en: "Furniture so that three people sit comfortably."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"

    - Classe: Mesa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis com bancada para várias pessoas."
        es: "Mueble con encimera para varias personas."
        en: "Furniture with countertop for several people."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureTABLE ]"

    - Classe: Armário.de.Livros
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis com gavetas deslizantes para guardar arquivos."
        es: "Mueble con cajones correderos para guardar archivos."
        en: "Furniture with sliding drawers to store files."
      Elementos:
        categoria.revit: "[ ST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"

    - Classe: Armário.de.Ferramentas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Gabinete técnico é uma peça de mobiliário para segurar, exibir e proteger aparelhos técnicos."
        es: "Mueble para guardar, sujetar, exponer o proteger las herramientas técnicas."
        en: "Technical cabinet is a piece of furniture to hold, display and protect technical appliances."
      Elementos:
        categoria.revit: "[ ST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"

    - Classe: Prateleira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para guardar livros ou outros itens."
        es: "Mueble para guardar libros u otros artículos."
        en: "Furniture to store books or other items."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSHELF ]"

    - Classe: Cadeira.Aula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Ensino
      Definição:
        pt: "Cadeira para sala de aula."
        es: "Silla para sala de aula."
        en: "Chair for classroom."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureCHAIR ]"

    - Classe: Mesa.Desenho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Ensino
      Definição:
        pt: "Mesa para desenho."
        es: "Mesa para dibujo."
        en: "Drawing table."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureDESK ]"

    - Classe: Mesa.Computador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Ensino
      Definição:
        pt: "Mesa para computadora."
        es: "Mesa para computador."
        en: "Computer table."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureTABLE ]"

    - Classe: Armário.Modelos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Ensino
      Definição:
        pt: "Armário para modelos."
        es: "Armário para modelos."
        en: "Cabinet for models."
      Elementos:
        categoria.revit: "[ ST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"

    - Classe: Armário.Livros
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Ensino
      Definição:
        pt: "Armário para libros."
        es: "Armário para libros."
        en: "Cabinet for books."
      Elementos:
        categoria.revit: "[ ST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"

    - Classe: Prateleira.Livros
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Ensino
      Definição:
        pt: "Prateleira para libros."
        es: "Estante para libros."
        en: "Shelf for books."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSHELF ]"

    - Classe: Cama.Hospitalar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Cama hospitalar."
        es: "Cama hospitalar."
        en: "Hospital bed."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Maca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Maca hospitalar."
        es: "Camilla hospitalar."
        en: "Hospital stretcher."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"

    - Classe: Cadeira.Paciente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Cadeira de paciente."
        es: "Silla para paciente."
        en: "Patient chair."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureCHAIR ]"

    - Classe: Poltrona.Paciente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Poltrona de paciente."
        es: "Poltrona para paciente."
        en: "Patient armchair."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"

    - Classe: Mesa.Atendimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Mesa para atendimento."
        es: "Mesa para atendimiento."
        en: "Service table."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureTABLE ]"

    - Classe: Armário.de.Roupa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Armário de roupa."
        es: "Armario de ropa."
        en: "Clothes closet."
      Elementos:
        categoria.revit: "[ ST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"

    - Classe: Armário.de.Medicinas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Armário para medicinas."
        es: "Armario para remedios."
        en: "Medicine cabinet."
      Elementos:
        categoria.revit: "[ ST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"

    - Classe: Prateleira.Medicinas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Mobiliários
        Niv3: Mobílias
        Niv4: Mob.Hospital
      Definição:
        pt: "Prateleira para medicinas."
        es: "Mueble para guardar libros u otros artículos."
        en: "Medicine shelf."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSHELF ]"

    - Classe: Telhado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Cobertura é a parte superior de um edifício, que o protégé contra os efeitos do clima. "
        es: "Tejado es la parte superior de un edificio, que lo protege contra los efectos de la intemperie."
        en: "Roof is the upper part of a building, which protects it against the effects of the weather."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Verde
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado ecológico com camadas drenantes e captadores de agua de chuva."
        es: "Tejado verde ecológico, con capa drenante e captación de aguas pluviales."
        en: "Ecological roof with drainage layers and rainwater catchers."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Barril
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado ou teto com forma semicilíndrica."
        es: "Tejado con forma semicilíndrica."
        en: "Roof or ceiling with a semi-cylindrical shape."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofBARREL_ROOF ]"

    - Classe: Telhado.Borboleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Móveis com bancada e gavetas opcionais para uma única pessoa."
        es: "Tejado con dos vertientes, cada una de las cuales desciende hacia el alero."
        en: "Furniture with countertop and optional drawers for a single person."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofBUTTERFLY_ROOF ]"

    - Classe: Telhado.Cúpula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado hemisférico."
        es: "Tejado semiesférica."
        en: "Hemispherical roof."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofDOME_ROOF ]"

    - Classe: Telhado.Plano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado sem inclinação ou com apenas uma ligeira inclinação para drenar a água de chuva."
        es: "Tejado sin pendiente o con solo una ligera pendiente para drenar el agua de lluvia."
        en: "Roof without slope or with only a slight slope to drain rainwater."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofFLAT_ROOF ]"

    - Classe: Telhado.Livre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado na forma livre."
        es: "Tejado en forma libre."
        en: "Roof in free form."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofFREEFORM ]"

    - Classe: Telhado.Inclinado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado com uma única inclinação."
        es: "Tejado a una sola vertiente."
        en: "Roof with a single slope."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofSHED_ROOF ]"

    - Classe: Telhado.2.Aguas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado inclinado para baixo em duas partes a partir de uma cumeeira central, de modo a formar uma empena em cada extremidade."
        es: "Tejado que se inclina hacia abajo en dos partes desde una cumbrera central para formar un hastial en cada extremo."
        en: "Roof sloped downwards in two parts from a central ridge so as to form a gable at each end."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofGABLE_ROOF ]"

    - Classe: Telhado.4.Aguas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado com extremidades inclinadas e lados que se encontram numa projeção inclinada."
        es: "Tejado con extremos inclinados y lados que se unen en un saliente inclinado."
        en: "Roof with sloping ends and sides that meet in a sloping projection."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofHIP_ROOF ]"

    - Classe: Telhado.Agua.Furtada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado com uma extremidade de quatro águas truncando uma empena."
        es: "Tejado con un extremo a cuatro aguas que trunca un hastial."
        en: "Roof with a hipped end truncating a gable."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofHIPPED_GABLE_ROOF ]"

    - Classe: Telhado.Mansarda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado com de cada lado parte inferior mais íngreme e parte superior mais rasa."
        es: "Tejado con fondo más empinado a cada lado y parte superior menos profunda."
        en: "Roof with steeper bottom on each side and shallower top."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofMANSARD_ROOF ]"

    - Classe: Telhado.Mansarda.Americana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado inclinado para baixo em duas partes a partir de uma cumeeira central, de modo a formar uma empena em cada extremidade."
        es: "Tejado se inclina hacia abajo en dos partes desde una cumbrera central para formar un hastial en cada extremo."
        en: "Roof sloped downwards in two parts from a central ridge so as to form a gable at each end."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofGAMBREL_ROOF ]"

    - Classe: Telhado.Pavilhão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado de quadril piramidal."
        es: "Tejado piramidal a cuatro aguas."
        en: "Pyramidal hip roof."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofPAVILION_ROOF ]"

    - Classe: Telhado.Arco.Iris
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Formas
      Definição:
        pt: "Telhado de duas águas em forma de amplo arco gótico, com superfícies convexas e levemente inclinadas."
        es: "Tejado a dos aguas en forma de amplio arco gótico, con superficies convexas y ligeramente inclinadas."
        en: "Gable roof in the shape of a wide Gothic arch, with convex and slightly sloping surfaces."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofRAINBOW_ROOF ]"

    - Classe: Beiral.Frente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Beiral
      Definição:
        pt: "Telhados: acabamento do beiral."
        es: "Alero del tejado: terminación."
        en: "Roofs: eaves finish."
      Elementos:
        categoria.revit: "[ OST_Fascia ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Beiral.Forro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Beiral
      Definição:
        pt: "Telhados: forro interno do beiral."
        es: "Alero del tejado: cielorraso interno."
        en: "Roofs: inner lining of the eaves."
      Elementos:
        categoria.revit: "[ OST_RoofSoffit ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Calha.Moldura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do beiral tipo moldura."
        es: "Alero del tejado: canaleta de agua pluvial tipo moldura."
        en: "Roofs: frame-type eaves rainwater gutter."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Calha.Americana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do beiral tipo americana."
        es: "Alero del tejado: canaleta de agua pluvial tipo americana."
        en: "Roofs: rainwater gutter of the American type eaves."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Calha.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do beiral tipo quadrada."
        es: "Alero del tejado: canaleta de agua pluvial tipo cuadrada."
        en: "Roofs: square type eaves rainwater gutter."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Calha.Rincão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do telhado para o rincão."
        es: "Alero del tejado: canaleta de agua pluvial para el rincón."
        en: "Roofs: rainwater gutter from the roof to the corner."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Abertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Perímetro
      Definição:
        pt: "Telhados: aberturas."
        es: "Tejados y cubiertas:: aperturas."
        en: "Roofs: openings."
      Elementos:
        categoria.revit: "[ OST_RoofOpening ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Perímetro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Perímetro
      Definição:
        pt: "Telhados: arestas interiores."
        es: "Tejados y cubiertas: aristas interiores."
        en: "Roofs: interior edges."
      Elementos:
        categoria.revit: "[ OST_RoofsInteriorEdges ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Camada.de.Telhado
      Definição:
        pt: "Telhados: projeção."
        es: "Tejados y cubiertas: projeção."
        en: "Roofs: projection."
      Elementos:
        categoria.revit: "[ OST_RoofsProjection ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Núcleo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Camada.de.Telhado
      Definição:
        pt: "Telhados: núcleo."
        es: "Tejados y cubiertas: núcleo."
        en: "Roofs: core."
      Elementos:
        categoria.revit: "[ OST_RoofsStructure ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telhado.Substrato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Coberturas
        Niv3: Telhados
        Niv4: Camada.de.Telhado
      Definição:
        pt: "Telhados: substrato."
        es: "Tejados y cubiertas: substrato."
        en: "Roofs: substrate."
      Elementos:
        categoria.revit: "[ OST_RoofsSubstrate ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Lâmpada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada é uma fonte de luz artificial, como uma lâmpada ou tubo."
        es: "Una lámpara es una fuente de luz artificial, como una lámpara o un tubo."
        en: "A lamp is an artificial light source, such as a lamp or tube."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLamp ]"

    - Classe: Lâmpada.Fluorescente.Compacta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada fluorescente com um fator de forma compacto produzida pela modelagem do tubo."
        es: "Lámpara fluorescente con un factor de forma compacto producido por conformación de tubo."
        en: "Fluorescent lamp with a compact form factor produced by tube shaping."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampCOMPACTFLUORESCENT ]"

    - Classe: Lâmpada.Fluorescente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada de descarga tipicamente tubular na qual a maior parte da luz é emitida por uma ou várias camadas."
        es: "Una lámpara de descarga típicamente tubular en la que la mayor parte de la luz es emitida por una o más capas."
        en: "A typically tubular discharge lamp in which most of the light is emitted by one or more layers."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampFLUORESCENT ]"

    - Classe: Lâmpada.Alta.Pressão.Mercúrio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada de descarga na qual a maior parte da luz é emitida por mercúrio excitante em alta pressão."
        es: "Lámpara de descarga en la que la mayor parte de la luz es emitida por la excitación de mercurio a alta presión."
        en: "A discharge lamp in which most of the light is emitted by exciting mercury at high pressure."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampHIGHPRESSUREMERCURY ]"

    - Classe: Lâmpada.Alta.Pressão.Sódio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada de descarga na qual a maior parte da luz é emitida pela excitação de sódio a alta pressão."
        es: "Lámpara de descarga en la que la mayor parte de la luz se emite por la excitación del sodio a alta presión."
        en: "A discharge lamp in which most of the light is emitted by the excitation of sodium at high pressure."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampHIGHPRESSURESODIUM ]"

    - Classe: Lâmpada.LED
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada (Light Emitting Diode) de estado sólido que usa diodos emissores de luz como fonte de luz."
        es: "Lámpara de estado sólido que utiliza diodos emisores de luz como fuente de luz."
        en: "Solid-state Light Emitting Diode that uses light-emitting diodes as a light source."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampLED ]"

    - Classe: Lâmpada.OLED
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada (Organic Light Emitting Diode) de estado sólido que usa diodos emissores de luz como fonte de luz."
        es: "Lámpara de estado sólido que utiliza diodos emisores de luz como fuente de luz."
        en: "Solid-state Organic Light Emitting Diode that uses light-emitting diodes as a light source."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampOLED ]"

    - Classe: Lâmpada.Halógena
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada incandescente na qual um filamento de tungstênio é selado num envelope de transporte compacto preenchido."
        es: "Lámpara incandescente en la que un filamento de tungsteno está sellado en un sobre de transporte compacto y lleno."
        en: "Incandescent lamp in which a tungsten filament is sealed in a compact, filled transport envelope."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampHALOGEN ]"

    - Classe: Lâmpada.Iodetos.Metálicos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada de descarga na qual a maior parte da luz é emitida pela excitação de um haleto metálico. Usada em iluminação pública, industrial e esportiva."
        es: "Lámpara de descarga en la que la mayor parte de la luz se emite por la excitación de un halogenuro metálico. Usada en iluminación pública, industrial y deportiva."
        en: "A discharge lamp in which most of the light is emitted by the excitation of a metal halide. Used in public, industrial and sports lighting."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampMETALHALIDE ]"

    - Classe: Lâmpada.Incandescente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Lâmpadas
      Definição:
        pt: "Lâmpada que emite luz passando uma corrente elétrica através de um filamento de fio de tungstênio."
        es: "Una lámpara que emite luz haciendo pasar una corriente eléctrica a través de un filamento de alambre de tungsteno."
        en: "A lamp that emits light by passing an electric current through a tungsten wire filament."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcLampTUNGSTENFILAMENT ]"

    - Classe: Luminária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Luminária é um recipiente concebido para o uso de uma ou mais lâmpadas."
        es: "Una luminaria es un recipiente diseñado para el uso de una o más lámparas."
        en: "A light fixture is a container designed for the use of one or more lamps."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLightFixture ]"

    - Classe: Luminária.Direcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Luminária que se considera ter um comprimento ou área de superfície a partir da qual emite luz."
        es: "Una luminaria que se considera que tiene una longitud o área de superficie desde la cual emite luz."
        en: "A luminaire that is considered to have a length or surface area from which it emits light."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLightFixtureDIRECTIONSOURCE ]"

    - Classe: Luminária.Spot
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Luminária considerada de área desprezível e que emite luz com intensidade uniforme."
        es: "Luminaria considerada de superficie insignificante y que emite luz con intensidad uniforme."
        en: "Luminaire considered to have a negligible area and that emits light with uniform intensity."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLightFixturePOINTSOURCE ]"

    - Classe: Luminária.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Luminária com finalidade específica de direcionar os ocupantes numa emergência, como um sinal."
        es: "Una luminaria con el propósito específico de dirigir a los ocupantes en caso de emergencia, como señal."
        en: "A luminaire with the specific purpose of directing occupants in an emergency, as a signal."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures ]"
        classe.ifc: "[ IfcLightFixtureSECURITYLIGHTING ]"

    - Classe: Fonte.de.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Fonte de luz para análise da distribuição do fluxo luminoso."
        es: "Foco de luz usado para distribuir el flujo luminoso."
        en: "Light source for luminous flux distribution analysis."
      Elementos:
        categoria.revit: "[ OST_LightingFixtureSource ]"
        classe.ifc: "[ IfcLightFixture ]"

    - Classe: Feixe.de.Luz
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Linha direcional de luz para análise da distribuição do fluxo luminoso."
        es: "Dirección de la luz usada para distribuir el flujo luminoso."
        en: "Directional line of light for analysis of luminous flux distribution."
      Elementos:
        categoria.revit: "[ OST_LightLine ]"
        classe.ifc: "[ IfcLightFixture ]"

    - Classe: Luz
      Hierarquia:
        Niv1: Conceitos
        Niv2: Luminotécnicos
        Niv3: Iluminação
        Niv4: Luminárias
      Definição:
        pt: "Fonte de luz para análise da distribuição do fluxo luminoso."
        es: "Foco de luz usado para distribuir el flujo luminoso."
        en: "Light source for luminous flux distribution analysis."
      Elementos:
        categoria.revit: "[ OST_Lights ]"
        classe.ifc: "[ IfcLightFixture ]"

    - Classe: Placa.Informativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Comunicação
        Niv3: Visual
        Niv4: Informativa
      Definição:
        pt: "Placa de informação visual."
        es: "Placa de información visual."
        en: "Visual information board."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignal ]"

    - Classe: Totem.Informativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Comunicação
        Niv3: Visual
        Niv4: Informativa
      Definição:
        pt: "Totem com informação visual."
        es: "Totem con información visual."
        en: "Totem with visual information."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcSignal ]"

    - Classe: Cornija
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ornamentos
        Niv3: De.Paredes
        Niv4: Frisos
      Definição:
        pt: "Friso tipo cornija de parede."
        es: "Friso ornamental tipo cornisa de pared."
        en: "Wall cornice type frieze."
      Elementos:
        categoria.revit: "[ OST_Cornices ]"
        classe.ifc: "[ IfcOpeningElementRECESS ]"

    - Classe: Borda.Laje
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ornamentos
        Niv3: De.Paredes
        Niv4: Frisos
      Definição:
        pt: "Friso tipo borda de laje saliente."
        es: "Friso ornamental tipo borde de losa sobresaliente."
        en: "Frieze type edge of protruding slab."
      Elementos:
        categoria.revit: "[ OST_EdgeSlab ]"
        classe.ifc: "[ IfcSlab ]"

    - Classe: Nicho.Entalhado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Ornamentos
        Niv3: De.Paredes
        Niv4: Frisos
      Definição:
        pt: "Friso tipo entalhes estriados."
        es: "Friso ornamental tipo moldura ranurada."
        en: "Grooved notch type trim."
      Elementos:
        categoria.revit: "[ OST_Reveals ]"
        classe.ifc: "[ IfcOpeningElementRECESS ]"

    - Classe: Elevador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Elevadores
      Definição:
        pt: "Elevador é um equipamento mecânico para uma ligação de circulação vertical para pessoas, veículos ou produtos."
        es: "Ascensor es um equipo mecánico para establecer conexión de circulación vertical para personas, vehículos o productos."
        en: "Elevator is a mechanical equipment for a vertical circulation connection for people, vehicles or products."
      Elementos:
        categoria.revit: "[ OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"

    - Classe: Montacarga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Elevadores
      Definição:
        pt: "Montacarga é um equipamento mecânico para uma ligação de circulação vertical para equipamentos ou produtos."
        es: "Ascensor es um equipo mecánico para establecer conexión de circulación vertical para equipamientos o productos."
        en: "Load mount is a mechanical equipment for a vertical circulation connection for equipment or products."
      Elementos:
        categoria.revit: "[ OST_VerticalCirculation ]"
        classe.ifc: "[ IfcTransportElementELEVATOR ]"

    - Classe: Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa é uma passagem inclinada que proporciona uma ligação de circulação para pessoas ou veículos. Para ABNT NBR 9050 de acessibilidade a inclinação longitudinal máxima de 8,33% (1:12) em novos projetos."
        es: "Una rampa es una pasarela inclinada que proporciona un enlace de tráfico para personas o vehículos. Para ABNT NBR 9050 de acesibilidad la inclinación longitudinal máxima de 8,33% (1:12) en nuevos proyectos."
        en: "A ramp is an inclined walkway that provides a traffic link for people or vehicles. For ABNT NBR 9050 of accessibility the maximum longitudinal inclination of 8.33% (1:12) in new projects."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRamp ]"

    - Classe: Lance.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Trecho reto contínuo de rampa entre dois patamares."
        es: "Trecho recto continuo de rampa entre dos descansos."
        en: "Continuous straight stretch of ramp between two levels."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampFlight ]"

    - Classe: Lance.Curvo.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Trecho curvo contínuo de rampa entre dois patamares."
        es: "Trecho curvo continuo de rampa entre dos descansos."
        en: "Continuous curved section of ramp between two levels."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampFlightSPIRAL ]"

    - Classe: Lance.Reto.Rampa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Lance de rampa reto."
        es: "Trecho de rampa recto."
        en: "Straight ramp throw."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampFlightSTRAIGHT ]"

    - Classe: Rampa.Espiral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa com formato circular ou elíptico."
        es: "Rampa con formato circular o elíptico."
        en: "Ramp with circular or elliptical shape."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampSPIRAL_RAMP ]"

    - Classe: Rampa.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa fazendo uma volta de 180°, consistindo em dois lances retos conectados por um único patamar de descanso."
        es: "Rampa de um retorno de 180°, consistiendo en dos trechos rectos conectados por un único descanso."
        en: "Ramp making a 180° turn, consisting of two straight flights connected by a single resting landing."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampHALF_TURN_RAMP ]"

    - Classe: Rampa.U.Longo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa fazendo uma volta de 180°, consistindo em três lances retos conectados por dois patamares de descanso."
        es: "Rampa de um retorno de 180°, consistindo en tres trechos rectos conectados por dos descansos."
        en: "Ramp making a 180° turn, consisting of three straight flights connected by two rest landings."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampTWO_QUARTER_TURN_RAMP ]"

    - Classe: Rampa.L
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa fazendo uma curva de 90 °, consistindo em dois lances retos conectados por um patamar de descanso."
        es: "Rampa en 90°, consistiendo en dos trechos rectos conectados por un descanso."
        en: "Ramp making a 90° turn, consisting of two straight flights connected by a resting landing."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampQUARTER_TURN_RAMP ]"

    - Classe: Rampa.Reta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa reta composta por um lance único."
        es: "Rampa recta compuesta por un trecho."
        en: "Straight ramp consisting of a single flight."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampSTRAIGHT_RUN_RAMP ]"

    - Classe: Rampa.Reta.Dois.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampa reta composta por dois lances retos alinhados com patamar intermediário."
        es: "Rampa recta compuesta por dos trechos alineados con descanso intermediário."
        en: "Straight ramp composed of two straight flights aligned with an intermediate landing."
      Elementos:
        categoria.revit: "[ OST_Ramps ]"
        classe.ifc: "[ IfcRampTWO_STRAIGHT_RUN_RAMP ]"

    - Classe: Rampa.Incompleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: incompletas."
        es: "Rampas: incompletas."
        en: "Ramps: incomplete."
      Elementos:
        categoria.revit: "[ OST_RampsIncomplete ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Suporte.Lateral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: suporte lateral."
        es: "Rampas: suporte lateral."
        en: "Ramps: Side support."
      Elementos:
        categoria.revit: "[ OST_RampsStringer ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Suporte.Lateral.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: suporte lateral projeção cortada."
        es: "Rampas: suporte lateral projección cortada."
        en: "Ramps: side projection support cut out."
      Elementos:
        categoria.revit: "[ OST_RampsStringerAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Seta.Sobe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: seta de subida."
        es: "Rampas: flecha de subida."
        en: "Ramps: Up arrow."
      Elementos:
        categoria.revit: "[ OST_RampsUpArrow ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Seta.Desce
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: seta de descida."
        es: "Rampas: flecha de bajada."
        en: "Ramps: downhill arrow."
      Elementos:
        categoria.revit: "[ OST_RampsDownArrow ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Texto.Sobe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: texto de subida."
        es: "Rampas: texto de subida."
        en: "Ramps: Ascent text."
      Elementos:
        categoria.revit: "[ OST_RampsUpText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Texto.Desce
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: texto de descida."
        es: "Rampas: texto de bajada."
        en: "Ramps: Downhill text."
      Elementos:
        categoria.revit: "[ OST_RampsDownText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Rampa.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Rampas
      Definição:
        pt: "Rampas: projeção cortada."
        es: "Rampas: projección cortada."
        en: "Ramps: Cut projection."
      Elementos:
        categoria.revit: "[ OST_RampsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada é uma circulação vertical que permite que os ocupantes de um edifício se dirigirem a outros andares caminhando, sem utilizar elevadores."
        es: "Las escaleras son una circulación vertical que permite a los ocupantes de um prédio se dirigir a otros pisos caminando, sem utilizar ascensores."
        en: "A staircase is a vertical circulation that allows the occupants of a building to move to other floors by walking, without using elevators."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStair ]"

    - Classe: Lance.Escada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Lance de escada reta ou curva inclui componentes de uma única 'corrida' de degraus. inclui os degraus e as vigas laterais caso haja. "
        es: "El tramo de escaleras recto o curvo incluye los componentes de un solo 'tránsito' de escalones. Incluye escalones y vigas laterales, si los hubiera."
        en: "Straight or curved flight of stairs includes components of a single 'run' of steps. includes steps and side beams, if any."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlight ]"

    - Classe: Lance.Escada.Curvo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com linha de percurso curva."
        es: "Tramo de escaleras con línea de recorrido curva."
        en: "Flight of stairs with curved travel line."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightCURVED ]"

    - Classe: Lance.Escada.Livre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com uma linha de percurso de forma livre (e limites externos)."
        es: "Tramo de escaleras con una línea de camino de forma libre (y límites exteriores)."
        en: "Run of stairs with a free-form path line (and outer boundaries)."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightFREEFORM ]"

    - Classe: Lance.Escada.Espiral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com linha de caminhada circular ou elíptica."
        es: "Tramo de escaleras con línea de paso circular o elíptica."
        en: "Flight of stairs with circular or elliptical walking line."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightSPIRAL ]"

    - Classe: Lance.Escada.Reto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com uma linha de percurso reta."
        es: "Tramo de escaleras con línea recta de recorrido."
        en: "Flight of stairs with a straight line of travel."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightSTRAIGHT ]"

    - Classe: Lance.Escada.Compensado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Lance de escada com uma linha de percurso incluindo seções retas e curvas."
        es: "Tramo de escaleras con una línea de camino que incluye tramos rectos y curvos."
        en: "Flight of stairs with a path line including straight and curved sections."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairFlightWINDER ]"

    - Classe: Escada.Marinheiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada tipo marinheiro, composta por uma série de barras ou degraus entre dois elementos verticais. Pode ter gaiola de proteção."
        es: "Escalera tipo marinero, compuesta por una serie de barras o peldaños entre dos elementos verticales. Puede tener una jaula antivuelco."
        en: "Sailor-type ladder, composed of a series of bars or steps between two vertical elements. It can have a roll cage."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairLADDER ]"

    - Classe: Escada.Caracol
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada em formato circular, muitas vezes sem patamares."
        es: "Escalera circular, a menudo sin descansillos."
        en: "Circular staircase, often without landings."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairSPIRAL_STAIR ]"

    - Classe: Escada.T
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada com um lance reto central que se divide em dois lances laterais a 90°."
        es: "Escalera con un tramo recto central que se divide en dos tramos laterales a 90°."
        en: "Staircase with a central straight flight that divides into two lateral flights at 90°."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairDOUBLE_RETURN_STAIR ]"

    - Classe: Escada.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada fazendo uma curva de 180°, consistindo em dois lances retos conectados por um patamar de meio espaço."
        es: "Escalera que realiza un giro de 180°, que consta de dos tramos rectos conectados por un rellano de medio espacio."
        en: "Staircase making a 180° turn, consisting of two straight flights connected by a half-space landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairHALF_TURN_STAIR ]"

    - Classe: Escada.U.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada que consiste num lance com um meio enrolador, que faz uma curva de 180°."
        es: "Escalera que consiste en un vuelo con un medio sinuoso, que realiza un giro de 180°."
        en: "Ladder consisting of a flight with a winding medium, which makes a 180° turn."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairHALF_WINDING_STAIR ]"

    - Classe: Escada.L
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de 2 lances retos conectados por 1 patamar plano."
        es: "Escalera de 2 tramos rectos conectados por 1 descanso plano."
        en: "Ladder of 2 straight flights connected by 1 flat landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairQUARTER_TURN_STAIR ]"

    - Classe: Escada.L.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de 2 lances retos conectados por 1 patamar de degrais compensados."
        es: "Escalera de 2 tramos rectos conectados por 1 descanso de escalones compensados."
        en: "Ladder of 2 straight flights connected by 1 landing of compensated steps."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairQUARTER_WINDING_STAIR ]"

    - Classe: Escada.3.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de 3 lances retos conectados por 2 patamares planos."
        es: "Escalera de 3 tramos rectos conectados por 2 descansos planos."
        en: "Ladder of 3 straight flights connected by 2 flat landings."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_QUARTER_TURN_STAIR ]"

    - Classe: Escada.3.Lances.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de 3 lances retos conectados por 2 patamares de degraus compendados."
        es: "Escalera de 3 tramos rectos conectados por 2 descansos de escalones terminados."
        en: "Staircase of 3 straight flights connected by 2 landings of completed steps."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_QUARTER_WINDING_STAIR ]"

    - Classe: Escada.4.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de 4 lances retos conectados por 3 patamares planos."
        es: "Escalera con 4 tramos rectos conectados por 3 descansos planos."
        en: "Ladder with 4 straight flights connected by 3 flat landings."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTHREE_QUARTER_TURN_STAIR ]"

    - Classe: Escada.4.Lances.Compensada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de 4 lances retos conectados por 3 patamares de degraus compendados."
        es: "Escalera con 4 tramos rectos conectados por 3 descansos de escalones terminados."
        en: "Staircase with 4 straight flights connected by 3 levels of completed steps."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTHREE_QUARTER_WINDING_STAIR ]"

    - Classe: Escada.Reta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de um lance reto entre dois andares."
        es: "Escalera de un tramo recto entre dos plantas."
        en: "Staircase of a straight flight between two floors."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairSTRAIGHT_RUN_STAIR ]"

    - Classe: Escada.Reta.Dois.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de dois lances retos alinhados com um patamar intermediário."
        es: "Escalera de dos tramos rectos alineados con un descanso intermedio."
        en: "Staircase of two straight flights aligned with an intermediate landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_STRAIGHT_RUN_STAIR ]"

    - Classe: Escada.Curva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada curva que se estende de um nível."
        es: "Escalera curva que se extiende desde un nivel."
        en: "Curved staircase extending from one level."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairCURVED_RUN_STAIR ]"

    - Classe: Escada.Curva.2.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada curva que se estende de um nível dividida em dois lances com patamar intermediário."
        es: "Escalera curva que se extiende desde un nivel dividido en dos tramos con descanso intermedio."
        en: "Curved staircase that extends from one level divided into two flights with intermediate landing."
      Elementos:
        categoria.revit: "[ OST_Stairs ]"
        classe.ifc: "[ IfcStairTWO_CURVED_RUN_STAIR ]"

    - Classe: Escada.Multiplos.Andares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada de múltiples andares."
        es: "Escalera de varios pisos."
        en: "Multi-storey staircase."
      Elementos:
        categoria.revit: "[ OST_MultistoryStairs ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Interrupção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Interrupção"
        es: "Escaleras: marca de interrupción."
        en: "Ladder Interruption"
      Elementos:
        categoria.revit: "[ OST_StairsCutMarks ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Interrupção.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Interrupção Projeção"
        es: "Escaleras: marca de interrupción por encima del corte."
        en: "Ladder Interruption Projection"
      Elementos:
        categoria.revit: "[ OST_StairsCutMarksAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Patamar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Patamar"
        es: "Escalera: rellano."
        en: "Landing Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsLandings ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Naris
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Naris"
        es: "Escalera: proyección del borde del escalón."
        en: "Naris Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsNosingLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Naris.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Naris Projeção"
        es: "Escaleras: proyección del borde del escalón por encima del corte."
        en: "Naris Projection Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsNosingLinesAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Contorno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Contorno"
        es: "Escaleras: líneas externas."
        en: "Contour Staircase"
      Elementos:
        categoria.revit: "[ OST_StairsOutlines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Contorno.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Contorno Projeção"
        es: "Escaleras: líneas exteriores por encima del corte."
        en: "Stair Contour Projection"
      Elementos:
        categoria.revit: "[ OST_StairsOutlinesAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Seta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Seta"
        es: "Escaleras: línea de camino."
        en: "Arrow Ladder"
      Elementos:
        categoria.revit: "[ OST_StairsPaths ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Seta.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Seta Projeção"
        es: "Escaleras: línea de camino por encima del corte."
        en: "Ladder Arrow Projection"
      Elementos:
        categoria.revit: "[ OST_StairsPathsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Degrau.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Degrau Linha"
        es: "Escaleras: líneas de espejos."
        en: "Stair Step Line"
      Elementos:
        categoria.revit: "[ OST_StairsRiserLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Degrau.Linha.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Degrau Linha Projeção"
        es: "Escaleras: líneas de espejo por encima del corte."
        en: "Ladder Step Line Projection"
      Elementos:
        categoria.revit: "[ OST_StairsRiserLinesAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Lance
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Lance"
        es: "Escaleras: trecho."
        en: "Ladder Throw"
      Elementos:
        categoria.revit: "[ OST_StairsRuns ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Esboço.Limite
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Limite"
        es: "Escaleras esbozadas: líneas de contorno."
        en: "Ladder Outline Limit"
      Elementos:
        categoria.revit: "[ OST_StairsSketchBoundaryLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Esboço.Patamar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Patamar"
        es: "Escaleras esbozadas: líneas de rellano."
        en: "Ladder Sketch Landing"
      Elementos:
        categoria.revit: "[ OST_StairsSketchLandingCenterLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Esboço.Caminho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Caminho"
        es: "Escaleras esbozadas: líneas de camino."
        en: "Ladder Sketch Path"
      Elementos:
        categoria.revit: "[ OST_StairsSketchPathLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Esboço.Degraus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Degraus"
        es: "Escaleras esbozadas: líneas de espejos."
        en: "Stair Sketch Steps"
      Elementos:
        categoria.revit: "[ OST_StairsSketchRiserLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Esboço.Lances
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Esboço Lances"
        es: "Escaleras esbozadas: tirar líneas."
        en: "Stair Sketch Flights"
      Elementos:
        categoria.revit: "[ OST_StairsSketchRunLines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Suporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Suporte"
        es: "Soporte de escalera"
        en: "Ladder Support"
      Elementos:
        categoria.revit: "[ OST_StairsSupports ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Suporte.Lateral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Suporte Lateral"
        es: "Soporte lateral de escalera"
        en: "Ladder Side Support"
      Elementos:
        categoria.revit: "[ OST_StairsStringerCarriage ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Suporte.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Suporte Projeção"
        es: "Proyección de soporte de escalera"
        en: "Ladder Support Projection"
      Elementos:
        categoria.revit: "[ OST_StairsSupportsAboveCut ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Degraus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Degraus"
        es: "Escalones"
        en: "Stair Steps"
      Elementos:
        categoria.revit: "[ OST_StairsTrisers ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Degraus.Numeração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Degraus Numeração"
        es: "Numeración de escalones de escalera"
        en: "Ladder Steps Numbering"
      Elementos:
        categoria.revit: "[ OST_StairsTriserNumbers ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Seta.Sobe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Seta Sobe"
        es: "Escalera flechas de subida"
        en: "Ladder Arrow Climbs"
      Elementos:
        categoria.revit: "[ OST_StairsUpArrows ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Texto.Sobe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Texto Sobe"
        es: "Texto Subir de escaleras"
        en: "Text Ladder Climbs"
      Elementos:
        categoria.revit: "[ OST_StairsUpText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Seta.Desce
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Seta Desce"
        es: "Escalera flecha bajada"
        en: "Ladder Arrow Descends"
      Elementos:
        categoria.revit: "[ OST_StairsDownArrows ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escada.Texto.Desce
      Hierarquia:
        Niv1: Conceitos
        Niv2: Circulações
        Niv3: Verticales
        Niv4: Escadas
      Definição:
        pt: "Escada Texto Desce"
        es: "Texto Bajar de escaleras"
        en: "Text Ladder Descends"
      Elementos:
        categoria.revit: "[ OST_StairsDownText ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Sensor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Sensor é um dispositivo que mede uma quantidade física e a converte num sinal que pode ser lido."
        es: "Un sensor es un dispositivo que mide una cantidad física y la convierte en una señal que se puede leer."
        en: "A sensor is a device that measures a physical quantity and converts it into a signal that can be read."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensor ]"

    - Classe: Sensor.de.Monóxido.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta monóxido de carbono."
        es: "Dispositivo que identifica o detecta monóxido de carbono."
        en: "A device that identifies or detects carbon monoxide."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCOSENSOR ]"

    - Classe: Sensor.de.Dióxido.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta dióxido de carbono."
        es: "Dispositivo que identifica o detecta el dióxido de carbono."
        en: "A device that identifies or detects carbon dioxide."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCO2SENSOR ]"

    - Classe: Sensor.de.Condutância
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que detecta ou detecta condutância elétrica."
        es: "Un dispositivo que detecta o detecta la conductancia eléctrica."
        en: "A device that detects or detects electrical conductance."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCONDUCTANCESENSOR ]"

    - Classe: Sensor.de.Contato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou detecta contato, como para detectar se uma porta está fechada."
        es: "Un dispositivo que detecta o detecta el contacto, por ejemplo, para detectar si una puerta está cerrada."
        en: "A device that senses or detects contact, such as to detect if a door is closed."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCONTACTSENSOR ]"

    - Classe: Sensor.de.Sismos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que sente ou detecta a onda sísmica e mede a intensidade sísmica em caso de terremoto."
        es: "Dispositivo que detecta o detecta la onda sísmica y mide la intensidad sísmica en caso de terremoto."
        en: "A device that senses or detects the seismic wave and measures the seismic intensity in the event of an earthquake."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorEARTHQUAKESENSOR ]"

    - Classe: Sensor.de.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo detector combinado (multi-critério). Pode detectar presença de calor, fogo e fumaça."
        es: "Dispositivo detector combinado (multicriterio). Puede detectar la presencia de calor, fuego y humo."
        en: "Combined detector device (multi-criteria). It can detect the presence of heat, fire and smoke."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFIRESENSOR ]"

    - Classe: Sensor.de.Fluxo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta fluxo num fluido."
        es: "Un dispositivo que identifica o detecta el flujo en un fluido."
        en: "A device that identifies or detects flow in a fluid."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFLOWSENSOR ]"

    - Classe: Sensor.de.Detecção.Objeto.Estranho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que sente ou detecta objetos estranhos que interferem com a rede de energia."
        es: "Un dispositivo que detecta o detecta objetos extraños que interfieren con la red eléctrica."
        en: "A device that senses or detects foreign objects that interfere with the power grid."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFOREIGNOBJECTDETECTIONSENSOR ]"

    - Classe: Sensor.de.Geada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta congelamento numa janela."
        es: "Dispositivo que identifica o detecta la congelación en una ventana."
        en: "Device that identifies or detects freezing in a window."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFROSTSENSOR ]"

    - Classe: Sensor.de.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que detecta ou detecta concentração de gás (exceto co2)."
        es: "Dispositivo que detecta o detecta la concentración de gases (distintos del CO2)."
        en: "Device that detects or detects gas concentration (other than CO2)."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorGASSENSOR ]"

    - Classe: Sensor.de.Calor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta calor."
        es: "Un dispositivo que identifica o detecta el calor."
        en: "A device that identifies or detects heat."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorHEATSENSOR ]"

    - Classe: Sensor.de.Umidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta umidade."
        es: "Dispositivo que identifica o detecta humedad."
        en: "Device that identifies or detects moisture."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorHUMIDITYSENSOR ]"

    - Classe: Sensor.de.Identificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que lê uma etiqueta, como para obter acesso a uma porta ou elevador."
        es: "Un dispositivo que lee una etiqueta, como para acceder a una puerta o ascensor."
        en: "A device that reads a label, such as to gain access to a door or elevator."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorIDENTIFIERSENSOR ]"

    - Classe: Sensor.de.Concentração.de.Íons
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que sente ou detecta a concentração de íon, como para medir a dureza da água."
        es: "Dispositivo que detecta la concentración de iones, por ejemplo, para medir la dureza del agua."
        en: "A device that senses or detects the concentration of ion, such as to measure the hardness of water."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorIONCONCENTRATIONSENSOR ]"

    - Classe: Sensor.de.Nível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou detecta o nível de preenchimento, como para um tanque."
        es: "Un dispositivo que detecta o detecta el nivel de llenado, como en el caso de un tanque."
        en: "A device that senses or detects the fill level, such as for a tank."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorLEVELSENSOR ]"

    - Classe: Sensor.de.Luz
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta luz."
        es: "Un dispositivo que identifica o detecta la luz."
        en: "A device that identifies or detects light."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorLIGHTSENSOR ]"

    - Classe: Sensor.de.Umidade.do.Solo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que sente ou detecta umidade."
        es: "Dispositivo que detecta o detecta humedad."
        en: "Device that senses or detects moisture."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorMOISTURESENSOR ]"

    - Classe: Sensor.de.Movimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta movimento."
        es: "Un dispositivo que identifica o detecta movimiento."
        en: "A device that identifies or detects motion."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorMOVEMENTSENSOR ]"

    - Classe: Sensor.de.Obstáculo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que detecta ou detecta quaisquer obstáculos."
        es: "Dispositivo que detecta o detecta cualquier obstáculo."
        en: "Device that detects or detects any obstacles."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorOBSTACLESENSOR ]"

    - Classe: Sensor.de.pH
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta acidez."
        es: "Dispositivo que identifica o detecta la acidez."
        en: "Device that identifies or detects acidity."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorPHSENSOR ]"

    - Classe: Sensor.de.Pressão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que sente ou detecta pressão."
        es: "Dispositivo que detecta o percibe la presión."
        en: "Device that senses or senses pressure."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorPRESSURESENSOR ]"

    - Classe: Sensor.de.Radiação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que sente ou detecta radiação."
        es: "Dispositivo que detecta o detecta radiación."
        en: "A device that senses or detects radiation."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorRADIATIONSENSOR ]"

    - Classe: Sensor.de.Radioatividade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou detecta a decaimento atômico."
        es: "Dispositivo que detecta o desintegración atómica."
        en: "A device that senses or detects atomic decay."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorRADIOACTIVITYSENSOR ]"

    - Classe: Sensor.de.Chuva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou coleta informações relacionadas à chuva."
        es: "Un dispositivo que percibe o recopila información relacionada con la lluvia."
        en: "A device that perceives or collects information related to rainfall."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorRAINSENSOR ]"

    - Classe: Sensor.de.Fumaça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta fumaça."
        es: "Dispositivo que identifica o detecta humo."
        en: "Device that identifies or detects smoke."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorSMOKESENSOR ]"

    - Classe: Sensor.de.Profundidade.da.Neve
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou mede a profundidade da neve acumulada."
        es: "Un dispositivo que percibe o mide la profundidad de la nieve acumulada."
        en: "A device that perceives or measures the depth of accumulated snow."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorSNOWDEPTHSENSOR ]"

    - Classe: Sensor.de.Som
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta som."
        es: "Un dispositivo que identifica o detecta sonido."
        en: "A device that identifies or detects sound."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorSOUNDSENSOR ]"

    - Classe: Sensor.de.Temperatura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que identifica ou detecta temperatura."
        es: "Dispositivo que identifica o detecta la temperatura."
        en: "Device that identifies or detects temperature."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorTEMPERATURESENSOR ]"

    - Classe: Sensor.de.Trem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que é colocado na extremidade traseira do último vagão de um trem atuando num equipamento fixo."
        es: "Un dispositivo que es conectado a la parte trasera del último vagón de un tren que actúa sobre un equipo fijo."
        en: "A device that is placed at the rear end of the last car of a train acting on a fixed equipment."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorTRAINSENSOR ]"

    - Classe: Sensor.de.Desvio.Ferroviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que detecta ou detecta a posição de uma lâmina de um amv."
        es: "Un dispositivo que detecta o detecta la posición de una cuchilla de un AMV ferroviario."
        en: "A device that detects or detects the position of a blade of an amv."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorTURNOUTCLOSURESENSOR ]"

    - Classe: Sensor.de.Roda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou detecta a passagem de uma roda."
        es: "Un dispositivo que detecta el paso de una rueda."
        en: "A device that senses or detects the passage of a wheel."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorWHEELSENSOR ]"

    - Classe: Sensor.de.Vento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Telemetrias
        Niv3: MQTT
        Niv4: Sensores
      Definição:
        pt: "Dispositivo que percebe ou detecta a velocidade e direção do fluxo de ar."
        es: "Un dispositivo que percibe o detecta la velocidad y la dirección del flujo de aire."
        en: "A device that perceives or senses the speed and direction of airflow."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorWINDSENSOR ]"

    - Classe: Tomada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Tomadas.Elétricas
      Definição:
        pt: "Tomada é um dispositivo instalado num ponto para receber um ou mais plugues inseridos."
        es: "Enchufes son dispositivos instalados para recibir uno o más enchufes insertados."
        en: "Socket is a device installed at a point to receive one or more inserted plugs."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutlet ]"

    - Classe: Tomada.de.Energia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Tomadas.Elétricas
      Definição:
        pt: "Tomada de energia embutida na parede usada para dispositivos elétricos."
        es: "Enchufe de energia embutido en la pared, usada para dispositivos eléctricos."
        en: "Built-in wall power outlet used for electrical devices."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletPOWEROUTLET ]"

    - Classe: Tomada.de.Energia.Sobrepor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Tomadas.Elétricas
      Definição:
        pt: "Tomada de energia de sobrepor na parede usada para dispositivos elétricos."
        es: "Enchufe de energia externa a la pared, usada para dispositivos eléctricos."
        en: "Wall mounted power outlet used for electrical devices."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletPOWEROUTLET ]"

    - Classe: Conector.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Tomadas.Elétricas
      Definição:
        pt: "Porta fornece os meios para um elemento se conectar a outros elementos."
        es: "Proporciona los medios para que un elemento se conecte con otros elementos."
        en: "Port provides the means for an element to connect to other elements."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPort ]"

    - Classe: Caixa.3E
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Caixas.Piso.Elétricas
      Definição:
        pt: "Caixa de 3 tomadas de Energia para instalar em contrapisos ou pisos elevados. 116 x 116 x 110 mm."
        es: "Caja de 3 enchufes de Energia combinados para instalar en contrapisos o pisos elevados. 116 x 116 x 110 mm."
        en: "Box of 3 Power outlets to install on subfloors or raised floors. 116 x 116 x 110 mm."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletCOMMUNICATIONSOUTLET ]"

    - Classe: Interruptor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de luz simples. Aciona uma única lâmpada ou conjunto de lâmpadas. É o mais comum em residências."
        es: "Interruptor de luz simple. Activa una sola lámpara o conjunto de lámparas. Es el más común en los hogares."
        en: "Simple light switch. Activates a single lamp or set of lamps. It is the most common in homes."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTARTER ]"

    - Classe: Interruptor.Duplo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de luz duplo. Possui duas teclas para controlar duas lâmpadas ou circuitos distintos."
        es: "Interruptor de luz doble. Dispone de dos teclas para controlar dos lámparas o circuitos diferentes."
        en: "Dual light switch. It has two keys to control two different lamps or circuits."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceKEYPAD ]"

    - Classe: Interruptor.Triplo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de luz triplo. Possui três teclas para controlar lâmpadas ou circuitos distintos."
        es: "Interruptor de luz doble. Dispone de dos teclas para controlar dos lámparas o circuitos diferentes."
        en: "Triple light switch. It has three keys to control different lamps or circuits."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceKEYPAD ]"

    - Classe: Interruptor.3W
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de luz paralelo Three-Way. Permite acionar uma mesma lâmpada de dois locais diferentes, ideal para corredores e escadas."
        es: "Interruptor de luz paralelo de tres vías. Permite activar la misma lámpara desde dos lugares diferentes, ideal para pasillos y escaleras."
        en: "Three-Way parallel light switch. Allows you to activate the same lamp from two different places, ideal for corridors and stairs."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceTOGGLESWITCH ]"

    - Classe: Interruptor.4W
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de luz intermediário Four-Way. Usado em conjunto com dois interruptores paralelos para controlar uma lâmpada de três ou mais pontos."
        es: "Interruptor de luz intermedio de cuatro vías. Se utiliza junto con dos interruptores paralelos para controlar una lámpara de tres o más puntos."
        en: "Four-Way Intermediate Light Switch. Used in conjunction with two parallel switches to control a three- or more-point lamp."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceTOGGLESWITCH ]"

    - Classe: Interruptor.Dimmer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor que permite ajustar a intensidade da luz."
        es: "Interruptor que le permite ajustar la intensidad de la luz."
        en: "Switch that allows you to adjust the intensity of the light."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceDIMMERSWITCH ]"

    - Classe: Interruptor.de.Toque
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de acionamento por toque."
        es: "Interruptor de gatillo táctil."
        en: "Touch trigger switch."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTARTER ]"

    - Classe: Interruptor.Inteligente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor inteligente. Pode ser controlado por celular ou assistente virtual, ideal para automação residencial."
        es: "Interruptor inteligente. Se puede controlar por celular o asistente virtual, ideal para domótica."
        en: "Smart switch. It can be controlled by cell phone or virtual assistant, ideal for home automation."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTARTER ]"

    - Classe: Interruptor.Temporizador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor temporizador. Desliga a luz após um tempo programado, útil para economia de energia."
        es: "Interruptor temporizador. Apaga la luz después de un tiempo programado, útil para ahorrar energía."
        en: "Timer switch. Turns off the light after a programmed time, useful for energy saving."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTARTER ]"

    - Classe: Interruptor.Corda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de corda. Acionado por uma cordinha, usado em locais como banheiros ou closets."
        es: "Interruptor de cuerda. Se activa mediante una cuerda, utilizada en lugares como baños o armarios."
        en: "Rope switch. Activated by a string, used in places such as bathrooms or closets."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTARTER ]"

    - Classe: Interruptor.Cartão.Chave
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor Cartão. Comum em hotéis, ativa a energia do quarto ao inserir o cartão."
        es: "Interruptor de tarjeta. Común en los hoteles, activa la energía de la habitación al insertar la tarjeta."
        en: "Card Switch. Common in hotels, it activates the energy in the room when inserting the card."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTARTER ]"

    - Classe: Interruptor.de.Parada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor Botão de pressão. Aciona um equipamento."
        es: "Interruptor de botón. Activa un equipo."
        en: "Push button switch. Activates a piece of equipment."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSWITCHDISCONNECTOR ]"

    - Classe: Interruptor.Botão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor Botão de pressão. Aciona um equipamento."
        es: "Interruptor de botón. Activa un equipo."
        en: "Push button switch. Activates a piece of equipment."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSTART_AND_STOP_EQUIPMENT ]"

    - Classe: Interruptor.Momentâneo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor acionador de pressão. Aciona um equipamento enquanto estiver sendo pressionado."
        es: "Interruptor de botón. Activa un equipo mientras es presionado."
        en: "Pressure trigger switch. Activates a device while it is being pressed."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceMOMENTARYSWITCH ]"

    - Classe: Interruptor.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de parada de emergência. Desliga um equipamento."
        es: "Interruptor de parada de emergencia. Apaga un equipo."
        en: "Emergency stop switch. Turns off a machine."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceEMERGENCYSTOP ]"

    - Classe: Interruptor.MultiPosição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de parada de emergência. Desliga um equipamento."
        es: "Interruptor de parada de emergencia. Apaga un equipo."
        en: "Emergency stop switch. Turns off a machine."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceSELECTORSWITCH ]"

    - Classe: Interruptor.Contactor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor de contacto. Controla o acionamento de cargas elétricas de forma segura e eficiente em sistemas de alta potência. É um tipo de relé eletromecânico robusto, projetado para ligar e desligar motores, aquecedores, iluminação industrial e outros equipamentos pesados."
        es: "Interruptor de contacto. Controla el accionamiento de cargas eléctricas de forma segura y eficiente en sistemas de alta potencia. Es un tipo de relé electromecánico resistente que está diseñado para encender y apagar motores, calentadores, iluminación industrial y otros equipos pesados."
        en: "Contact switch. Controls the drive of electrical loads safely and efficiently in high-power systems. It is a type of rugged electromechanical relay that is designed to turn motors, heaters, industrial lighting, and other heavy equipment on and off."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceCONTACTOR ]"

    - Classe: Interruptor.Relé
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Interruptores
      Definição:
        pt: "Interruptor relé. Controlar circuitos elétricos de forma indireta, permitindo que uma corrente elétrica pequena acione ou desligue uma corrente maior. Atua como um comutador eletromecânico ou eletrônico, muito usado em automação residencial e industrial."
        es: "Interruptor de relé. Controlar los circuitos eléctricos indirectamente, permitiendo que una pequeña corriente eléctrica active o apague una corriente mayor. Actúa como un interruptor electromecánico o electrónico, ampliamente utilizado en la automatización doméstica e industrial."
        en: "Relay switch. Controlling electrical circuits indirectly, allowing a small electric current to trigger or turn off a larger current. It acts as an electromechanical or electronic switch, widely used in home and industrial automation."
      Elementos:
        categoria.revit: "[ OST_LightingFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcSwitchingDeviceRELAY ]"

    - Classe: QDL.Quadro.Distribuição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Quadros.Elétricos
      Definição:
        pt: "QDL Quadro Distribuição"
        es: "Cuadro de distribución QDL"
        en: "QDL Distribution Board"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoard ]"

    - Classe: QDL.Quadro.Distribuição.Residencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Quadros.Elétricos
      Definição:
        pt: "QDL Quadro Distribuição Residencial"
        es: "Cuadro de distribución residencial QDL"
        en: "QDL Residential Switchboard"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardCONSUMERUNIT ]"

    - Classe: QDF.Quadro.de.Força
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Quadros.Elétricos
      Definição:
        pt: "QDF Quadro de Força"
        es: "Cuadro de distribución de fuerza QDF"
        en: "QDF Power Frame"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardDISTRIBUTIONBOARD ]"

    - Classe: QGBT.Quadro.Geral.Baixa.Tensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Quadros.Elétricos
      Definição:
        pt: "QGBT Quadro Geral Baixa Tensão"
        es: "Cuadro de distribución general de baja tensión QGBT"
        en: "QGBT Low Voltage General Switchboard"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardSWITCHBOARD ]"

    - Classe: CCM.Centro.Controle.de.Motores
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Quadros.Elétricos
      Definição:
        pt: "CCM Centro Controle de Motores"
        es: "Centro de control de motores CCM"
        en: "CCM Motor Control Center"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardMOTORCONTROLCENTRE ]"

    - Classe: Conector.AudioVídeo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Tomada ou conector usada para um áudio ou dispositivo visual."
        es: "Enchufe utilizado por dispositivos audiovisuales."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletAUDIOVISUALOUTLET ]"

    - Classe: Conector.de.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Tomada ou conector usada para equipamentos de comunicação de conexão."
        es: "Enchufe utilizado para conectar equipos de telecomunicación."
        en: "Socket or connector used for connecting communication equipment."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletCOMMUNICATIONSOUTLET ]"

    - Classe: Conector.RJ45
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Tomada RJ45 para dados usada para conectar equipamentos de comunicações de dados em redes."
        es: "Enchufe RJ45 embutido en la pared para red de datos usados por equipos informáticos."
        en: "RJ45 data jack used to connect data communications equipment to networks."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletDATAOUTLET ]"

    - Classe: Conector.RJ11
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Tomada RJ11 usada para conectar equipamentos telefônicos."
        es: "Enchufe RJ11 embutido en la pared para conectar equipos de comunicaciones telefónicas."
        en: "RJ11 socket used to connect telephone equipment."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletTELEPHONEOUTLET ]"

    - Classe: Conector.RJ45.Sobrepor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Tomada RJ45 de sobrepor para dados usada para conectar equipamentos de comunicações de dados em redes."
        es: "Enchufe RJ45 externo de la pared para red de datos usados por equipos informáticos."
        en: "RJ45 data jack used to connect data communications equipment to networks."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletDATAOUTLET ]"

    - Classe: Conector.RJ11.Sobrepor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Tomada RJ11 de sobrepor usada para conectar equipamentos telefônicos."
        es: "Enchufe RJ11 externo de la pared para conectar equipos de comunicaciones telefónicas."
        en: "Overhead RJ11 socket used to connect telephone equipment."
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletTELEPHONEOUTLET ]"

    - Classe: Conector.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Tomadas.Lógicas
      Definição:
        pt: "Porta fornece os meios para um elemento de rede se conectar a outros elementos de rede."
        es: "Proporciona los medios para que un elemento de red se conecte con otros elementos de red."
        en: "Port provides the means for a network element to connect to other network elements."
      Elementos:
        categoria.revit: "[ OST_ElectricalConnector ]"
        classe.ifc: "[ IfcPort ]"

    - Classe: Rack.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Racks.Lógicos
      Definição:
        pt: "RDT Rack Distribuição Telecom"
        es: "Rack de distribución de telecomunicaciones RDT"
        en: "RDT Telecom Distribution Rack"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardDISTRIBUTIONFRAME ]"

    - Classe: Rack.Automação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Racks.Lógicos
      Definição:
        pt: "RDA Rack Distribuição Automação"
        es: "Rack de distribución de automatización RDA"
        en: "RDA Rack Distribution Automation"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardDISTRIBUTIONFRAME ]"

    - Classe: Rack.Servidores
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Racks.Lógicos
      Definição:
        pt: "RDS Rack Distribuição Servidores"
        es: "Rack de distribución de servidores RDS"
        en: "RDS Rack Distribution Servers"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardDISTRIBUTIONFRAME ]"

    - Classe: Quadro.Lógico.Programável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Racks.Lógicos
      Definição:
        pt: "CLP Quadro Lógico Programável"
        es: "Placa lógica programable PLC"
        en: "PLC Programmable Logic Board"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardDISPATCHINGBOARD ]"

    - Classe: Interface.Homem.Máquina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Lógicos
        Niv4: Racks.Lógicos
      Definição:
        pt: "IHM Interface Homem Máquina"
        es: "IHM Interface Hombre Máquina"
        en: "HMI Human Machine Interface"
      Elementos:
        categoria.revit: "[ OST_DataDevices : OST_ElectricalConnector : OST_ElectricalPowerSource ]"
        classe.ifc: "[ IfcDistributionBoardDISPATCHINGBOARD ]"

    - Classe: Caixa.8ED
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Combinados
        Niv4: Caixas.Piso.Combinadas
      Definição:
        pt: "Caixa de 4 tomadas de Energia e 4 tomadas de rede RJ45 combinadas para instalar em contrapisos. 158 x 252 x 50 mm."
        es: "Caja de 4 enchufes de Energia y 4 enchufes RJ45 de datos, combinados para instalar en contrapisos. 158 x 252 x 50 mm."
        en: "Box of 4 Power outlets and 4 RJ45 network outlets combined to install on subfloors. 158 x 252 x 50 mm."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletCOMMUNICATIONSOUTLET ]"

    - Classe: Caixa.PAS.Cega
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Combinados
        Niv4: Caixas.Piso.Combinadas
      Definição:
        pt: "Caixa de passagem para instalar em contrapisos, apoiada e aparafusada na laje. 170 x 170 x 42 mm"
        es: "Caja pasaje para instalar em contrapisos, apoyada y atornillada a la losa. 170 x 170 x 42 mm."
        en: "Junction box to install on subfloors, supported and screwed to the slab. 170 x 170 x 42 mm"
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcOutletCOMMUNICATIONSOUTLET ]"

    - Classe: Armazenador.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo de armazenamento de fluxo elétrico é um dispositivo no qual a energia elétrica é armazenada."
        es: "Un dispositivo de almacenamiento de flujo eléctrico es un dispositivo en el que se almacena energía eléctrica."
        en: "An electric flow storage device is a device in which electrical energy is stored."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDevice ]"

    - Classe: Bateria.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo para armazenar energia na forma química para que possa ser liberada como energia elétrica."
        es: "Dispositivo para almacenar energía en forma química para que pueda ser liberada en forma de energía eléctrica."
        en: "A device for storing energy in chemical form so that it can be released as electrical energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceBATTERY ]"

    - Classe: Capacitor.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo que armazena carga elétrica quando uma fonte de alimentação externa está presente."
        es: "Un dispositivo que almacena carga eléctrica cuando hay una fuente de alimentación externa."
        en: "A device that stores electrical charge when an external power supply is present."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceCAPACITOR ]"

    - Classe: Banco.de.Capacitores
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo que armazena energia elétrica quando uma fonte de alimentação externa."
        es: "Un dispositivo que almacena energía eléctrica cuando una fuente de alimentación externa."
        en: "A device that stores electrical energy when an external power supply."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceCAPACITORBANK ]"

    - Classe: Compensador.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo que é usado para fixar ou ajustar o parâmetro de energia elétrica, como perda de tensão ou potência."
        es: "Un dispositivo que se utiliza para fijar o ajustar el parámetro de la energía eléctrica, como el voltaje o la pérdida de energía."
        en: "A device that is used to fix or adjust the parameter of electrical energy, such as voltage or power loss."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceCOMPENSATOR ]"

    - Classe: Filtro.Harmônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo que injeta constantemente correntes que correspondem precisamente aos componentes harmônicos desenhados."
        es: "Dispositivo que inyecta constantemente corrientes que corresponden con precisión a los componentes armónicos diseñados."
        en: "Device that constantly injects currents that correspond precisely to the designed harmonic components."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceHARMONICFILTER ]"

    - Classe: Indutor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo usado em circuitos ou sistemas de potência devido à sua indutância, atuando como um componente de elétrica."
        es: "Un dispositivo utilizado en circuitos o sistemas de energía debido a su inductancia, que actúa como un componente de la energía eléctrica."
        en: "A device used in circuits or power systems due to its inductance, acting as a component of electrical power."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceINDUCTOR ]"

    - Classe: Banco.de.Indutores
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo que armazena energia elétrica num campo magnético usando a propriedade elétrica de indutância."
        es: "Dispositivo que almacena energía eléctrica en un campo magnético utilizando la propiedad eléctrica de la inductancia."
        en: "A device that stores electrical energy in a magnetic field using the electrical property of inductance."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceINDUCTORBANK ]"

    - Classe: Recarregador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Recarregador ou carregador de bateria é um dispositivo usado para colocar energia numa célula secundária ou recarregável."
        es: "Un cargador de batería es un dispositivo que se utiliza para alimentar una celda secundaria o recargable."
        en: "A battery charger is a device used to put power into a secondary or rechargeable cell."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceRECHARGER ]"

    - Classe: Fonte.de.Energia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumos.Elétricos
        Niv4: Fontes.Elétricas
      Definição:
        pt: "Dispositivo que fornece uma fonte alternativa de fonte de alimentação por tempo limitado em caso de falha."
        es: "Dispositivo que proporciona una fuente alternativa de suministro de energía durante un tiempo limitado en caso de fallo."
        en: "Device that provides an alternative source of power supply for a limited time in the event of a failure."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcElectricFlowStorageDeviceUPS ]"

    - Classe: Tanque
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Tanque é um reservatório ou um recipiente onde um fluido ou gás é armazenado para uso posterior."
        es: "Un tanque es un depósito o un recipiente donde se almacena un fluido o gas para su uso posterior."
        en: "A tank is a reservoir or a container where a fluid or gas is stored for later use."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTank ]"

    - Classe: Reservatório.Aberto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Reservatório aberto para contenção de algum insumo."
        es: "Reserva abierta para contener algún insumo."
        en: "Open reservoir for containment of some input."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankBASIN ]"

    - Classe: Reservatório.Fechado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Reservatório fechado utilizado para armazenar um fluido à pressão ambiente."
        es: "Reserva cerrada que se utiliza para almacenar algún insumo a presión ambiente."
        en: "A closed reservoir used to store a fluid at room pressure."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankSTORAGE ]"

    - Classe: Tanque.de.Pressão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Armazenar fluidos (líquidos ou gases) sob pressão interna superior à pressão atmosférica. Usado em diversos setores industriais, prediais e hospitalares. Sua função varia conforme o tipo de fluido, aplicação e sistema envolvido."
        es: "Almacene fluidos (líquidos o gases) a una presión interna superior a la presión atmosférica. Utilizado en diversos sectores industriales, de la construcción y hospitalarios. Su función varía según el tipo de fluido, la aplicación y el sistema involucrado."
        en: "Store fluids (liquids or gases) under internal pressure higher than atmospheric pressure. Used in various industrial, building and hospital sectors. Its function varies according to the type of fluid, application and system involved."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankBREAKPRESSURE ]"

    - Classe: Tanque.de.Expansão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Tanque em sistemas hidráulicos e térmicos fechados. Projetado para absorver variações de volume do fluido causadas por mudanças de temperatura. Ele protege o sistema contra sobrecarga de pressão, evitando danos a tubulações, válvulas e equipamentos."
        es: "Depósito en sistemas hidráulicos y térmicos cerrados. Diseñado para absorber las variaciones de volumen de fluido causadas por los cambios de temperatura. Protege el sistema de sobrecargas de presión, evitando daños a tuberías, válvulas y equipos."
        en: "Tank in closed hydraulic and thermal systems. Designed to absorb fluid volume variations caused by temperature changes. It protects the system from pressure overload, preventing damage to pipes, valves, and equipment."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankEXPANSION ]"

    - Classe: Tanque.de.Expansão.e.Alimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Tanque em sistemas hidráulicos e térmicos fechados. Projetado para alimentar o sistema e absorver variações de volume do fluido causadas por mudanças de temperatura. Ele protege o sistema contra sobrecarga de pressão, evitando danos a tubulações, válvulas e equipamentos. "
        es: "Depósito en sistemas hidráulicos y térmicos cerrados. Diseñado para alimentar el sistema y absorber las variaciones de volumen de fluido causadas por los cambios de temperatura. Protege el sistema de sobrecargas de presión, evitando daños a tuberías, válvulas y equipos."
        en: "Tank in closed hydraulic and thermal systems. Designed to feed the system and absorb fluid volume variations caused by temperature changes. It protects the system from pressure overload, preventing damage to pipes, valves, and equipment."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankFEEDANDEXPANSION ]"

    - Classe: Bandeja.de.Retenção.de.Óleo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Contem vazamentos ou derramamentos de óleo em equipamentos industriais, elétricos ou mecânicos. Evita que o óleo contaminado se espalhe, protegendo o ambiente e facilitando a manutenção."
        es: "Contiene fugas o derrames de aceite en equipos industriales, eléctricos o mecánicos. Evita que el aceite contaminado se propague, protegiendo el medio ambiente y facilitando el mantenimiento."
        en: "Contains oil leaks or spills in industrial, electrical, or mechanical equipment. It prevents contaminated oil from spreading, protecting the environment and facilitating maintenance."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankOILRETENTIONTRAY ]"

    - Classe: Vaso.de.Pressão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Recipiente fechado usado para armazenar fluidos ou gases a uma pressão diferente da pressão do ambiente."
        es: "Un recipiente sin abrir que se utiliza para almacenar fluidos o gases a una presión distinta a la presión ambiente."
        en: "An unopened container used to store fluids or gases at a pressure other than ambient pressure."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankPRESSUREVESSEL ]"

    - Classe: Vaso.de.Contenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Armazenamento
        Niv4: Tanques
      Definição:
        pt: "Modelo de reservatório fechado."
        es: "Modelo de reservorio cerrado."
        en: "Closed reservoir model."
      Elementos:
        categoria.revit: "[ OST_FabricationContainment : OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcTankVESSEL ]"

    - Classe: Medidor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Medidor de vazão é um dispositivo usado para medir a vazão num sistema."
        es: "Un medidor de flujo es un dispositivo que se utiliza para medir el flujo en un sistema."
        en: "A flow meter is a device used to measure flow in a system."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeter ]"

    - Classe: Medidor.de.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Medidor usado para monitorar o tráfego de dados."
        es: "Medidor utilizado para monitorear el tráfico de datos."
        en: "Meter used to monitor data traffic."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeter ]"

    - Classe: Medidor.de.Elétrica.Convencional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Medidor elétrico ou medidor de energia é um dispositivo que mede a quantidade de energia elétrica."
        es: "El medidor eléctrico o medidor de energía es un dispositivo que mide la cantidad de energía eléctrica."
        en: "Electric meter or energy meter is a device that measures the amount of electrical energy."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcFlowMeterENERGYMETER ]"

    - Classe: Medidor.de.Elétrica.Inteligente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Medidor que auxilia a monitorar o consumo de energia elétrica. Tem interfaces de comunicação local e remota, indicadores de qualidade de energia, corte e religamento com relé interno, alarmes e eventos antifraude. Podem atender Tarifa Branca e Micro e Minigeração Distribuída."
        es: "Medidor que ayuda a controlar el consumo de electricidad. Cuenta con interfaces de comunicación local y remota, indicadores de calidad de energía, corte y reconexión con relé interno, alarmas y eventos antifraude. Pueden servir Tarifa Blanca y Micro y Minigeneración Distribuida."
        en: "Meter that helps to monitor electricity consumption. It has local and remote communication interfaces, power quality indicators, cut-off and reclosing with internal relay, alarms and anti-fraud events. They can serve White Tariff and Distributed Micro and Minigeneration."
      Elementos:
        categoria.revit: "[ OST_ElectricalFixtures : OST_ElectricalConnector ]"
        classe.ifc: "[ IfcFlowMeterENERGYMETER ]"

    - Classe: Medidor.de.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Dispositivo que mede a quantidade de gás."
        es: "Dispositivo que mide la cantidad de gas."
        en: "Device that measures the amount of gas."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterGASMETER ]"

    - Classe: Medidor.de.Combustível.Fóssil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Dispositivo que mede a quantidade de combustíveis fósseis."
        es: "Dispositivo que mide la cantidad de combustibles fósiles."
        en: "Device that measures the amount of fossil fuels."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterOILMETER ]"

    - Classe: Medidor.de.Agua.Residencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Consumo
        Niv4: Medidores
      Definição:
        pt: "Dispositivo que mede a quantidade de água."
        es: "Dispositivo que mide la cantidad de agua."
        en: "Device that measures the amount of water."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterWATERMETER ]"

    - Classe: Gerador.Solar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Geradores.Solares
      Definição:
        pt: "Dispositivo solar converte a radiação solar em outra energia, como corrente elétrica ou energia térmica."
        es: "El dispositivo solar convierte la radiación solar en otra energía, como la corriente eléctrica o la energía térmica."
        en: "Solar device converts solar radiation into other energy, such as electric current or thermal energy."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcSolarDevice ]"

    - Classe: Gerador.Solar.Coletor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Geradores.Solares
      Definição:
        pt: "Dispositivo que converte a radiação solar em energia térmica (aquecimento de água, etc.)."
        es: "Dispositivo que convierte la radiación solar en energía térmica (calentamiento de agua, etc.)."
        en: "A device that converts solar radiation into thermal energy (water heating, etc.)."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcSolarDeviceSOLARCOLLECTOR ]"

    - Classe: Gerador.Solar.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Geradores.Solares
      Definição:
        pt: "Dispositivo que converte a radiação solar em corrente elétrica."
        es: "Dispositivo que convierte la radiación solar en corriente eléctrica."
        en: "A device that converts solar radiation into electric current."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcSolarDeviceSOLARPANEL ]"

    - Classe: Medidor.Solar.Bidirecional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Medidores.Solares
      Definição:
        pt: "Medem a energia solar gerada, o consumo, a energia armazenada nas baterias, energia importada ou exportada da rede."
        es: "Miden la energía solar generada, el consumo, la energía almacenada en baterías, la energía importada o exportada de la red."
        en: "They measure the solar energy generated, consumption, energy stored in batteries, energy imported or exported from the grid."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterENERGYMETER ]"

    - Classe: Inversor.Solar.OnGrid
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Medidores.Solares
      Definição:
        pt: "Converte a energia gerada pelos painéis solares (CC -> CA). Sincroniza com a rede pública, permitindo que o excedente de energia seja injetado nela."
        es: "Convierte la energía generada por los paneles solares (CC-> CA). Se sincroniza con la red pública, lo que permite inyectar energía excedente en ella."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterENERGYMETER ]"

    - Classe: Inversor.Solar.Híbrido
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Medidores.Solares
      Definição:
        pt: "Medem a energia solar gerada, o consumo, a energia armazenada nas baterias, energia importada ou exportada da rede."
        es: "Miden la energía solar generada, el consumo, la energía almacenada en baterías, la energía importada o exportada de la red."
        en: "They measure the solar energy generated, consumption, energy stored in batteries, energy imported or exported from the grid."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterENERGYMETER ]"

    - Classe: Medidor.Eólico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Insumos
        Niv3: Insumo.Gerado
        Niv4: Medidores.Eólicos
      Definição:
        pt: "Dispositivo que mede a quantidade de energia eólica produzida."
        es: "Un dispositivo que mide la cantidad de energía eólica producida."
        en: "A device that measures the amount of wind energy produced."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcFlowMeterENERGYMETER ]"

    - Classe: Continente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "Continente."
        es: "Continente"
        en: "Continent."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: SubContinente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "SubContinente."
        es: "SubContinente"
        en: "SubContinent."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: Bioma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "Região que define características da vida do ambiente natural."
        es: "Región que define características de vida del ambiente natural"
        en: "Region that defines characteristics of life in the natural environment."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: País
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "País."
        es: "País"
        en: "Country."
      Elementos:
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        en: "Geographic Region of Brazil. of Brazil there are 5 main Geographic Regions."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Intermediate Geographic Region. Defined by the IBGE of Brazil, there are 133 Intermediate Geographic Regions, of a larger scale, which are articulated by regional capitals or large urban centers. Designed to organize the territory by articulating the Immediate Geographic Regions through a higher hierarchical pole differentiated from the flows of private and public management and the existence of urban functions of greater complexity."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Immediate geographic region. Defined by the IBGE of Brazil, there are 510 Geographic Regions of smaller scale, they are articulated by medium and small cities. It is in these centers that the population seeks what they need on a daily basis: buying products, looking for a job, accessing health and education services and solving issues in public agencies, such as the INSS, the Ministry of Labor and Justice."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "State."
      Elementos:
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        en: "Capital of a State in Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Capital City of a state located in the southern region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Capital City of a State located in the Southeast region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Capital City of a State located in the Northern region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Capital City of a state located in the Northeast region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        en: "Capital City of a state located in the Midwest region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        en: "City located in the southern region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        en: "City located in the Midwest region of Brazil."
      Elementos:
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        categoria.revit: "[ null ]"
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
        en: "Local climate zone (FTZ) according to Stewart and Oke's methodology for qualifying heat islands in urban areas."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Marco.Referencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ifcreferent define uma posição num deslocamento específico ao longo de uma curva de alinhamento."
        es: "Ifcreferent define una posición en un desplazamiento específico a lo largo de una curva de alineación."
        en: "Ifcreferent defines a position at a specific offset along an alignment curve."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentBOUNDARY ]"

    - Classe: Marco.de.Fronteira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Representa onde um limite administrativo (cidade ou estado) ou de manutenção (empresas ou regionais diferentes) cruza o elemento linear (trilhos ou estradas) que está sendo medido. "
        es: "Representa el punto en el que un límite administrativo (ciudad o estado) o de mantenimiento (diferentes empresas o regiones) interseca el elemento lineal (vías férreas o carreteras) que se está midiendo."
        en: "Represents where an administrative (city or state) or maintenance boundary (different companies or regionals) intersects the linear element (rails or roads) being measured."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentINTERSECTION ]"

    - Classe: Marco.de.Cruzamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "É a localização de uma interseção especificada pelo nome do referente. o local de intersecção das linhas de referência de ruas da intersecção. não é precisa ou determinística. "
        es: "Es la ubicación de una intersección especificada por el nombre del referente. La ubicación de la intersección de las líneas de referencia de calle de la intersección. No es preciso ni determinista."
        en: "It is the location of an intersection specified by the name of the referent. the intersection location of the intersection's street reference lines. it is not precise or deterministic."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentPOSITION ]"

    - Classe: Marco.de.Localização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Usado para descrever completamente uma localização referenciada linearmente, dada pelo elemento line."
        es: "Se utiliza para describir completamente una ubicación a la que se hace referencia linealmente, dada por el elemento de línea."
        en: "Used to completely describe a linearly referenced location, given by the line element."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentKILOPOINT ]"

    - Classe: Marco.Quilométrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ponto em quilômetro."
        es: "Punto en kilómetro."
        en: "Point in kilometer."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentLANDMARK ]"

    - Classe: Marco.Geográfico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "A referência é a localização de um ponto de referência físico visível no campo."
        es: "La referencia es la ubicación de un punto de referencia físico visible en el campo."
        en: "The reference is the location of a visible physical reference point in the field."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentMILEPOINT ]"

    - Classe: Marco.de.Milha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ponto em milha."
        es: "Punto en milla."
        en: "Point in mile."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentREFERENCEMARKER ]"

    - Classe: Estaca.de.Controle
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Marcador de referência é referente de notação, localizado na faixa de domínio da rodovia, ferrovia ou outro sistema de transporte espaçados a distâncias uniformes."
        es: "Un marcador de referencia es un referente de notación, ubicado en el derecho de paso de una carretera, ferrocarril u otro sistema de transporte espaciado a distancias uniformes."
        en: "A reference marker is a notation referent, located in the right-of-way of a highway, railroad or other transportation system spaced at uniform distances."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentSTATION ]"

    - Classe: Estação.de.Medição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Estação."
        es: "Estación."
        en: "Season."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentSUPERELEVATIONEVENT ]"

    - Classe: Superelevação 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Especifica a superelevação (inclinação transversal) num local específico ao longo de um alinhamento de estrada, e o tipo de transição do local anterior. "
        es: "Especifica el peralte (talud transversal) en una ubicación específica a lo largo de una alineación de carretera y el tipo de transición desde la ubicación anterior."
        en: "Specifies the superelevation (transverse slope) at a specific location along a road alignment, and the type of transition from the previous location."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcReferentWIDTHEVENT ]"

    - Classe: Largura.de.Pista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Tipo de evento que especifica a largura num local específico ao longo de um alinhamento de estrada."
        es: "Tipo de evento que especifica la anchura en una ubicación específica a lo largo de una alineación de carretera."
        en: "Event type that specifies the width at a specific location along a road alignment."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ IfcGeographicElement ]"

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

    - Classe: Area.de.Planejamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "AP significa Area de Planejamento."
        es: "Area de Planeamiento"
        en: "AP stands for Planning Area."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Administrativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "RA significa Região Administrativa."
        es: "Región Administrativa"
        en: "RA stands for Administrative Region."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Area.de.Interesse.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "Área de Interesse Especial."
        es: "Area de Interes Especial"
        en: "Area of Special Interest."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Area.Restringida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "Área com restrições de ocupação"
        es: "Área con restricciones de ocupación"
        en: "Area with occupancy restrictions"
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "Zonas da cidade de Rio de Janeiro."
        es: "Zonas de la ciudad de Rio de Janeiro"
        en: "Areas of the city of Rio de Janeiro."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Bairro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "Bairro da cidade"
        es: "Barrio de la ciudad"
        en: "City Neighborhood"
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.de.Uso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "Zona de uso do zoneamento municipal da cidade de Rio de Janeiro."
        es: "Zona de uso de acurdo al zoneamiento municipal de la ciudad de Rio de Janeiro"
        en: "Zone of use of the municipal zoning of the city of Rio de Janeiro."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Macrozona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Zonificações
      Definição:
        pt: "Bairro da cidade"
        es: "Barrio de la ciudad"
        en: "City Neighborhood"
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcKerb ]"

    - Classe: Quadra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Frações
      Definição:
        pt: "Quadra de um bairro."
        es: "Cuadra barrial"
        en: "Block of a neighborhood."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcKerb ]"

    - Classe: Gleba
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Frações
      Definição:
        pt: "Terreno amplo que ainda não foi loteado."
        es: "Terreno amplio que aún no fue loteado"
        en: "Large land that has not yet been subdivided."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Loteamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Frações
      Definição:
        pt: "Loteamento urbano."
        es: "Loteamiento urbano"
        en: "Urban allotment."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Parcela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Frações
      Definição:
        pt: "Parcela urbana."
        es: "Parcela urbana"
        en: "Urban parcel."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Lote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: De.Planejamento
        Niv4: Frações
      Definição:
        pt: "Lote urbano."
        es: "Lote urbano"
        en: "Urban lot."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment ]"
        classe.ifc: "[ IfcZone ]"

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
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Bloco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Bloco edificado."
        es: "Block edificado"
        en: "Built block."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Edifício
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Edifício."
        es: "Edificio"
        en: "Building."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Casa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Casa."
        es: "Casa"
        en: "Home."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: HIS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Habitação de Interesse Social."
        es: "Habitación de Interes Social"
        en: "Social Interest Housing."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Galpão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Galpão."
        es: "Galpón"
        en: "Shed."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Edícula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Edícula."
        es: "Edícula"
        en: "Edicule."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Unidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Unidade."
        es: "Unidad"
        en: "Unity."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Setor.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Setor."
        es: "Sector"
        en: "Sector."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Divisão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Divisão."
        es: "División"
        en: "Division."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcVirtualElement ]"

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
        es: "Ambiente"
        en: "Environment."
      Elementos:
        categoria.revit: "[ OST_Rooms ]"
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Unidade.Habitação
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
        classe.ifc: "[ IfcVirtualElement ]"

    - Classe: Núcleo.de.Circulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Núcleo de Circulação."
        es: "Nucleo de circulación"
        en: "Circulation Center."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Hospital.Federal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Nacional."
        es: "Hospital gerenciado por el gobierno Nacional"
        en: "National Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Hospital.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Estadual."
        es: "Hospital gerenciado por un gobierno de la esfera Provincial"
        en: "State Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Hospital.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Municipal."
        es: "Hospital gerenciado por un gobierno de la esfera Municipal"
        en: "Municipal Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: UBS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "UBS Unidade Básica de Saúde. Atenção primária e preventiva de saúde ofereciada pelo SUS."
        es: "Unidad de Atención Médica de Emergencia tipo UBS do SUS"
        en: "UBS Basic Health Unit. Primary and preventive health care offered by the SUS."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: UPA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "UPA Unidade de Pronto Atendimento de Saúde. Urgências e emergências 24x7."
        es: "Unidad de Atención Médica de Emergencia tipo UPA do SUS"
        en: "UPA Emergency Health Care Unit. Urgencies and emergencies 24x7."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Universidade.Federal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Universidade Federal."
        es: "Universidad Federal"
        en: "Federal University."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Universidade.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Universidade Estadual."
        es: "Universidad gerenciada por un gobierno de la esfera Provincial"
        en: "State University."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escola.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Escola Estadual."
        es: "Escuela gerenciada por un gobierno de la esfera Provincial"
        en: "State School."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Escola.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Escola Municipal."
        es: "Escuela gerenciada por un gobierno de la esfera Municipal"
        en: "Municipal School."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Colégio.de.Aplicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Os colégios de aplicação são instituições de ensino vinculadas a universidades, com a missão de integrar teoria e prática na formação de alunos e professores."
        es: "Los colegios de aplicación son instituciones educativas vinculadas a las universidades, con la misión de integrar la teoría y la práctica en la formación de estudiantes y profesores."
        en: "The application colleges are educational institutions linked to universities, with the mission of integrating theory and practice in the training of students and teachers."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Instituiçao.de.Ensino.Militar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "As instituições de ensino militar abrangem colegios militares de educação fundamental e média como as escolas de ensino profissional das Forças Armadas."
        es: "Las instituciones de educación militar incluyen colegios militares de educación primaria y secundaria, así como las escuelas vocacionales de las Fuerzas Armadas."
        en: "Military education institutions include military elementary and secondary education colleges as well as the vocational schools of the Armed Forces."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Estação.Meteorológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación meteorológica administrada por el Instituto Nacional de Meteorología (INMET) dependiente del Ministerio de Agricultura y Ganadería."
        en: "Meteorological station managed by the National Institute of Meteorology (INMET) dependent on the Ministry of Agriculture and Livestock."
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
        es: "Estación meteorológica administrada por el Instituto Nacional de Meteorología (INMET) dependiente del Ministerio de Agricultura y Ganadería."
        en: "Automatic meteorological station managed by the National Institute of Meteorology (INMET) dependent on the Ministry of Agriculture and Livestock."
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
        es: "Estación meteorológica administrada por el Instituto Nacional de Meteorología (INMET) dependiente del Ministerio de Agricultura y Ganadería."
        en: "Conventional meteorological station managed by the National Institute of Meteorology (INMET) dependent on the Ministry of Agriculture and Livestock."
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
        en: "IBGE Index - Number of inhabitants per square kilometer measured by the Brazilian Institute of Geography and Statistics."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: Area.Pouco.Densa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Quantidade de habitantes por quilômetro quadrado medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Número de habitantes por kilómetro cuadrado medido por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE Index - Number of inhabitants per square kilometer measured by the Brazilian Institute of Geography and Statistics."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: IDU
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - IDU (Indice de Desenvolvimento Urbano) avalia a qualidade de vida e acesso a serviços urbanos medido pelo Instituto Brasileiro de Geografia e Estatística."
        es: "IDU (Índice de Desarrollo Urbano) evalúa la calidad de vida y el acceso a los servicios urbanos medidos por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE Index - IDU (Urban Development Index) evaluates the quality of life and access to urban services measured by the Brazilian Institute of Geography and Statistics."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: Taxa.Urbanização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Proporção entre população urbana e rural medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Proporción entre población urbana y rural medida por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE Index - Proportion between urban and rural population measured by the Brazilian Institute of Geography and Statistics."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: Expansão.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Medida de crescimento físico das cidades estabelecida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Medida del crecimiento físico de las ciudades establecida por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE Index - Measure of physical growth of cities established by the Brazilian Institute of Geography and Statistics."
      Elementos:
        categoria.revit: "[ null ]"
        classe.ifc: "[ null ]"

    - Classe: Locomotiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos que puxa ou empurra vagões ferroviários. Podem ser elétricas, diesel-elétricas ou a vapor."
        es: "Un vehículo ferroviario pesado que tira o empuja vagones de ferrocarril. Pueden ser eléctricos, diésel-eléctricos o de vapor."
        en: "A heavy rail vehicle that pulls or pushes railway cars. They can be electric, diesel-electric or steam."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Carga
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar mercadorias (grãos, minérios, combustíveis, contêineres)."
        es: "Vehículo pesado para circular sobre raíles para transportar mercancías (granos, minerales, combustibles, contenedores)."
        en: "Heavy vehicle to run on rails to transport goods (grains, ores, fuels, containers)."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Passageiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar pessoas, podem ser equipados com banheiros e instalações especiais."
        es: "Los vehículos pesados para circular sobre raíles para transportar personas, pueden equiparse con aseos e instalaciones especiales."
        en: "Heavy vehicles to run on rails to transport people, can be equipped with toilets and special facilities."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.Dormitório
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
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
        Niv2: De.Transportes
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
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo pesado para rodar sobre trilhos para transportar pessoas em entornos urbanos."
        es: "Vehículo pesado para circular sobre raíles para el transporte de personas en entornos urbanos."
        en: "Heavy vehicle to run on rails to transport people in urban environments."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Vagão.VLT
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Veículo Leve sobre Trilhos (VLT). Sistema de vagões articulados e bidirecionais para transportar pessoas no nível de entornos urbanos."
        es: "Veículo Liviano sobre Trilhos (VLT). Sistema de vagones articulados y bidireccionales para transportar personas em superficie de entornos urbanos."
        en: "Light Rail Vehicle (VLT). System of articulated and bidirectional wagons to transport people at the level of urban surroundings."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Trem.de.Alta.Velocidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Trem Bala ou de alta velocidade. Transita em velocidades que podem chegar a 300 km/h."
        es: "Tren bala o de alta velocidad. Viaja a velocidades que pueden alcanzar los 300 km/h."
        en: "Bullet or high-speed train. It travels at speeds that can reach 300 km/h."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: Trem.Bala
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Trem Bala ou de alta velocidade. Transita em velocidades que podem chegar a 300 km/h."
        es: "Tren bala o de alta velocidad. Viaja a velocidades que pueden alcanzar los 300 km/h."
        en: "Bullet or high-speed train. It travels at speeds that can reach 300 km/h."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleROLLINGSTOCK ]"

    - Classe: MagLev
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Ferroviários
        Niv4: Trens
      Definição:
        pt: "Trem de levitação magnética ou Maglev. Transita numa linha elevada sobre o chão que se propulsiona pelas forças atrativas e repulsivas do magnetismo usando supercondutores. "
        es: "Tren de levitación magnética o Maglev. Viaja en una línea elevada sobre el suelo que es impulsada por las fuerzas de atracción y repulsión del magnetismo utilizando superconductores."
        en: "Magnetic or Maglev levitation train. It travels on a line elevated over the ground that is propelled by the attractive and repulsive forces of magnetism using superconductors."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Trator
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo trator."
        es: "Vehículo de construcción tipo tractor."
        en: "Tractor-type construction vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Escavadeira.Hidráulica 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo escavadeira hidráulica."
        es: "Vehículo de construcción tipo excavadora hidráulica."
        en: "Hydraulic excavator type construction vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Retroescavadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo retroescavadeira."
        es: "Vehículo de trabajo tipo retroexcavadora."
        en: "Backhoe type work vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Motoniveladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo motoniveladora."
        es: "Vehículo de trabajo tipo motoniveladora."
        en: "Motor grader-type work vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Empilhadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo empilhadera para movimentação e empilhamento de paletes."
        es: "Vehículo de construcción tipo carretilla elevadora para manipulación y apilamiento de palets."
        en: "Forklift type construction vehicle for handling and stacking pallets."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Munk
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Maquinária
      Definição:
        pt: "Veículo de obra tipo caminão com guindaste incorporado."
        es: "Vehículo de construcción tipo camión con grúa incorporada."
        en: "Truck-type construction vehicle with built-in crane."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLETRACKED ]"

    - Classe: Guindaste.Telescópico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Guindastes
      Definição:
        pt: "Veículo de obra tipo caminão com sistema de içamento telescópico com alcance horizontal e vertical incorporado."
        es: "Vehículo de construcción tipo camión con sistema de elevación telescópico con alcance horizontal y vertical incorporado."
        en: "Truck-type construction vehicle with telescopic lifting system with built-in horizontal and vertical reach."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste movimentado sobre trilhos."
        es: "Estructura de operación tipo grúa movida sobre rieles."
        en: "Crane-type operation structure moved on rails."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Torre
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste torre alta que pode operar por rotação e translação."
        es: "Estructura de operación tipo grúa torre alta que puede operar por rotación y desplazamiento."
        en: "High tower crane type operation structure which can operate by rotation and travel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Lança
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste de pequeno porte que pode operar por rotação e translação."
        es: "Estructura de operación tipo grúa pequeña que puede operar por rotación y desplazamiento."
        en: "Small crane type operation structure that can operate by rotation and travel."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart : IfcTransportElement ]"

    - Classe: Guindaste.Ponte
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Guindastes
      Definição:
        pt: "Estrutura de operação tipo guindaste em formato de pórtico."
        es: "Estructura de operación tipo grúa en formato pórtico."
        en: "Crane-type operation structure in gantry format."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Caminhão.Baú
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
      Definição:
        pt: "Veículo com cabine e motor para tracionar semirreboques formando um conjunto articulado."
        es: "Vehículo con cabina y motor para traccionar semirremolques formando un conjunto articulado."
        en: "Vehicle with cabin and engine to pull semi-trailers forming an articulated set."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Ônibus
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
      Definição:
        pt: "Veículo de transporte coletivo tipo Sistema Bus Rapid Transit (BRT). Sistema de ônibus urbano de alta capacidad que opera en carriles exclusivos."
        es: "Vehículo de transporte público del sistema Bus Rapid Transit (BRT). Sistema de autobuses urbanos de alta capacidad que opera sobre rieles exclusivos."
        en: "Bus Rapid Transit (BRT) system public transport vehicle. High capacity urban bus system that operates on exclusive rails."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Microônibus
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
      Definição:
        pt: "Veículo de transporte coletivo com até 20 passageiros."
        es: "Vehículo de transporte público con capacidad para 20 pasajeros."
        en: "Public transport vehicle with up to 20 passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleCARGO ]"

    - Classe: Reboque
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
      Definição:
        pt: "Veículo não motorizado acoplado a outro."
        es: "Vehículo no motorizado acoplado a otro."
        en: "Non-motorized vehicle coupled to another."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Veículo.Misto
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
      Definição:
        pt: "Veículo que transporta cargas e passageiros simultaneamente."
        es: "Vehículo que transporta carga y pasajeros simultáneamente."
        en: "Vehicle that transports cargo and passengers simultaneously."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Veículo.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Pesados
      Definição:
        pt: "Veículos adaptados para funções específicas como ambulância, carro de bombeiro, transporte escolar, etc."
        es: "Vehículos adaptados para funciones específicas como ambulancia, camión de bomberos, transporte escolar, etc."
        en: "Vehicles adapted for specific functions such as ambulance, fire engine, school transport, etc."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Camioneta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Com peso bruto total (PBT) de até 3.500 kg são classificados como leves. Similar ao automóvel, mas com compartimento de carga."
        es: "Similar al coche, pero con un compartimento de carga."
        en: "With a total gross weight (GVW) of up to 3,500 kg, they are classified as light. Similar to the car, but with a cargo compartment."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Caminhonete
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Com peso bruto total (PBT) de até 3.500 kg são classificados como leves. Veículo misto com cabine e caçamba."
        es: "Vehículo mixto con cabina y cubo."
        en: "With a total gross weight (GVW) of up to 3,500 kg, they are classified as light. Mixed vehicle with cabin and bucket."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Automóvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Com peso bruto total (PBT) de até 3.500 kg são classificados como leves. Veículo leve para transporte de até 5 passageiros."
        es: "Vehículo ligero para transportar hasta 5 pasajeros."
        en: "With a total gross weight (GVW) of up to 3,500 kg, they are classified as light. Light vehicle for transporting up to 5 passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Motocicleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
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
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Veículo aberto e motorizado de duas rodas."
        es: "Vehículo abierto y motorizado de dos ruedas."
        en: "Open, motorized two-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Quadriciclo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Veículo aberto e motorizado de quatro rodas."
        es: "Vehículo abierto y motorizado de cuatro ruedas."
        en: "Open, motorized four-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Triciclo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Veículo aberto e motorizado de três rodas."
        es: "Vehículo abierto y motorizado de tres ruedas."
        en: "Open, motorized three-wheeled vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEWHEELED ]"

    - Classe: Bicicleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Terrestres
        Niv4: Veículos.Leves
      Definição:
        pt: "Veículo aberto de duas rodas alinhadas, movido pelo esforço do próprio usuário por meio de pedais."
        es: "Un vehículo abierto con dos ruedas alineadas, movido por el propio esfuerzo del usuario mediante pedales."
        en: "An open vehicle with two aligned wheels, moved by the user's own effort by means of pedals."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Petroleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de petróleo bruto."
        es: "Buque de carga de petróleo crudo."
        en: "Crude oil cargo ship."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Cargueiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga seca geral."
        es: "Buque de carga seca general."
        en: "General dry cargo ship."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Handysize
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga seca geral como grãos, cimento e aço, acessam portos pequenos com infraestrutura limitada."
        es: "Los buques de carga seca general como granos, cemento y acero, acceden a puertos pequeños con infraestructura limitada."
        en: "General dry cargo ships such as grain, cement and steel, access small ports with limited infrastructure."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Handymax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de cargas variadas, equipados com guindastes próprios, ideais para portos menores."
        es: "Buque de cargas variadas, equipado con grúas propias, ideal para puertos más pequeños."
        en: "Ship of varied cargoes, equipped with its own cranes, ideal for smaller ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Supramax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga seca como carvão e fertilizantes, semelhantes ao Handymax, mas com maior capacidade."
        es: "Barco de carga seca como carbón y fertilizante, similar al Handymax pero con mayor capacidad."
        en: "Dry cargo ship like coal and fertilizer, similar to the Handymax but with higher capacity."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Panamax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de grãos, carvão e petróleo, projetados para transitar pelo Canal do Panamá."
        es: "Buque de carga de granos, carbón y petróleo, diseñado para transitar por el Canal de Panamá."
        en: "Grain, coal and oil cargo ship, designed to transit the Panama Canal."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Neopanamax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga geral e contêineres. Adaptados às novas eclusas do Canal do Panamá."
        es: "Buque de carga general y contenedores. Adaptado a las nuevas esclusas del Canal de Panamá."
        en: "General cargo ship and containers. Adapted to the new locks of the Panama Canal."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Aframax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de petróleo bruto, de médio porte para rotas curtas e médias."
        es: "Buque de carga de crudo, de tamaño mediano para rutas cortas y medianas."
        en: "Crude oil cargo ship, medium-sized for short and medium routes."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Suezmax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de petróleo bruto, projetados para o Canal de Suez."
        es: "Buque de carga de petróleo crudo, diseñado para el Canal de Suez."
        en: "Crude oil cargo ship, designed for the Suez Canal."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Capesize
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio de carga de minério de ferro e carvão por rotas via Cabo da Boa Esperança ou Cabo Horn, pois são grandes demais para os canais de Suez e Panamá."
        es: "Buque de carga de mineral de hierro y carbón por rutas a través del Cabo de Buena Esperanza o el Cabo de Hornos, ya que son demasiado grandes para los canales de Suez y Panamá."
        en: "Cargo ship iron ore and coal by routes via Cape of Good Hope or Cape Horn, as they are too large for the Suez and Panama Canals."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Superpetroleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Carga de petróleo bruto para rotas intercontinentais, exigem portos especializados."
        es: "La carga de petróleo crudo para rutas intercontinentales requiere puertos especializados."
        en: "Crude oil cargo for intercontinental routes require specialized ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Ultrapetroleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Superpetroleiros usados em rotas entre Oriente Médio, Ásia e Europa, requerem terminais dedicados."
        es: "Los superpetroleros utilizados en las rutas entre Oriente Medio, Asia y Europa requieren terminales dedicadas."
        en: "Supertankers used on routes between the Middle East, Asia and Europe, require dedicated terminals."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Chinamax
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Carga minério de ferro entre Brasil e China, exigem portos com infraestrutura específica."
        es: "La carga de mineral de hierro entre Brasil y China requiere puertos con infraestructura específica."
        en: "Iron ore cargo between Brazil and China require ports with specific infrastructure."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Cruzeiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio turístico tipo cruzeiro de passageiros."
        es: "Crucero turístico para pasajeros."
        en: "Tourist cruise ship for passengers."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Militar
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio militar equipado com armamento o elementos bélicos."
        es: "Buque militar o equipado con armamentos o elementos bélicos."
        en: "Military ship equipped with weapons or war elements."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Científico
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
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
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Navios
      Definição:
        pt: "Navio veleiro projetado para alta velocidade, com casco estreito e três mastros altos. "
        es: "Velero diseñado para alta velocidad, con un casco estrecho y tres mástiles altos."
        en: "Sailboat designed for high speed, with a narrow hull and three high masts."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Rebocador
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Navio de apoio para o ingresso e egresso aos portos."
        es: "Buque de apoyo para las maniobras de ingreso y egreso a los puertos."
        en: "Support ship for entry and exit to ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Offshore
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação de apóio equipada com sistemas especializados para realizar tratamentos químicos e hidráulicos em poços de petróleo offshore. Offshore Support Vessels (OSV)."
        es: "Buque de apoyo equipado con sistemas especializados para realizar tratamientos químicos e hidráulicos en pozos petroleros offshore. Offshore Support Vessels (OSV)."
        en: "Support vessel equipped with specialized systems to perform chemical and hydraulic treatments in offshore oil wells. Offshore Support Vessels (OSV)."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Aliscafo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação de alta velocidade desenhada com hydrofoils para transportar passageiros. Geralmente usada entre cidades vizinhas ou portos próximos. Pode atingir cerca de 110 km/h (60 nós)."
        es: "Embarcación de alta velocidad diseñada con hydrofoils para transportar pasajeros. Generalmente usada entre ciudades vecinas o puertos cercanos. Pode llegar a 110 km/h (60 nudos)."
        en: "High-speed vessel designed with hydrofoils to carry passengers. Usually used between neighboring cities or nearby ports. It can reach about 110 km/h (60 knots)."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Ferry
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo ferry para transportar passageiros geralmente entre cidades vizinhas ou portos próximos."
        es: "Embarcación tipo ferry para transportar pasajeros generalmente entre ciudades vecinas o puertos cercanos."
        en: "A ferry-type vessel to transport passengers usually between neighboring cities or nearby ports."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Lancha
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo lancha de passeio ou esportiva."
        es: "Embarcación tipo lancha de paseo o deportiva."
        en: "Boat type boat for leisure or sport."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Bote
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo bote de pequeno tamanho."
        es: "Embarcación tipo bote de pequeno tamanho."
        en: "Small dinghy type vessel."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Iate
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo iate com estrutura de cabinas completas."
        es: "Embarcación tipo yate con estructura de cabinas completas."
        en: "Yacht-type vessel with full cabin structure."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Catamarã
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo catamarã de dois cascos paralelos."
        es: "Embarcación tipo catamarán de dos cascos paralelos."
        en: "Catamaran-type vessel with two parallel hulls."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEMARINE ]"

    - Classe: Veleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aquáticos
        Niv4: Embarcações
      Definição:
        pt: "Embarcação tipo veleiro de passeio ou esportivo."
        es: "Embarcación tipo velero de paseo o deportivo."
        en: "Sailboat type boat for leisure or sport."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Avião.de.Fuselagem.Larga
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Avião com dois corredores internos, usados em voos internacionais e de longa distância. Tipo Boeing ou AirBus."
        es: "Avión con dos pasillos internos, utilizado en vuelos internacionales y de larga distancia. Como Boeing o Airbus."
        en: "Airplane with two internal aisles, used on international and long-haul flights. Like Boeing or Airbus."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Avião.de.Fuselagem.Estreita
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Avião com um corredor interno, usado em voo internacionais e de longa distância. Tipo Boeing ou AirBus."
        es: "Avión con pasillo interno, utilizado en vuelos internacionales y de larga distancia. Como Boeing o Airbus."
        en: "Airplane with an internal aisle, used in international and long-haul flights. Like Boeing or Airbus."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Jet.Executivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Jet executivo tipo Learjet."
        es: "Jet ejecutivo tipo Learjet."
        en: "Learjet type executive jet."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Avioneta
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Aviões
      Definição:
        pt: "Avião de pequeno porte tipo avioneta turbohélice Cessna."
        es: "Avión pequeño tipo Cessna turbohélice."
        en: "Small aircraft type Cessna turboprop aircraft."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Helicoptero.Pistão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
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
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Helicópteros
      Definição:
        pt: "Helicóptero de grande porte."
        es: "Helicóptero grande."
        en: "Large helicopter."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Drone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Vants
      Definição:
        pt: "Drone ou UAS veículo aéreo não tripulado."
        es: "Vehículo aéreo no tripulado dron o UAS."
        en: "Drone or UAS unmanned aerial vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcVehicleVEHICLEAIR ]"

    - Classe: Vant
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Vants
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
        Niv2: De.Transportes
        Niv3: Aéreos
        Niv4: Vants
      Definição:
        pt: "Drone ou UAS veículo aéreo não tripulado."
        es: "Vehículo aéreo no tripulado dron o UAS."
        en: "Drone or UAS unmanned aerial vehicle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Central.Rodoviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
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
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Proteções
      Definição:
        pt: "Elemento contínuo de proteção lateral na borda da estrada de alta velocidade."
        es: "Elemento de protección lateral continuo en el borde de la carretera de alta velocidad."
        en: "Continuous side protection element at the edge of the high-speed road."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcBridge ]"

    - Classe: Ponte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Obras.de.Arte.Especial
      Definição:
        pt: "Estrutura sujeita a ação de carga em movimento, com posicionamento variável, aqui chamada de carga móvel, utilizada para transpor um obstáculo natural (rio, córrego, vale etc.)."
        es: "Estructura sometida a la acción de la carga en movimiento, con posicionamiento variable, aquí llamada carga móvil, utilizada para superar un obstáculo natural (río, arroyo, valle, etc.)."
        en: "Structure subject to the action of load in motion, with variable positioning, here called mobile load, used to overcome a natural obstacle (river, stream, valley, etc.)."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBridge ]"

    - Classe: Viaduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Obras.de.Arte.Especial
      Definição:
        pt: "Estrutura elevada para que os veículos possam transpor um obstáculo artificial como uma avenida, rodovia etc."
        es: "Estructura elevada para que los vehículos puedan superar un obstáculo artificial como una avenida, autopista, etc."
        en: "Elevated structure so that vehicles can overcome an artificial obstacle such as an avenue, highway, etc."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBridge ]"

    - Classe: Passarela.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Obras.de.Arte.Especial
      Definição:
        pt: "Estrutura elevada e longilínea, destinada a que os pedestres possam transpor obstáculos naturais e/ou artificiais. Exclusivamente para pedestres e/ou ciclistas."
        es: "Estructura elevada y alargada, destinada a que los peatones superen obstáculos naturales y/o artificiales. Exclusivo para peatones y/o ciclistas."
        en: "Elevated and elongated structure, intended for pedestrians to overcome natural and/or artificial obstacles. Exclusively for pedestrians and/or cyclists."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Túnel.Terrestre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Obras.de.Arte.Especial
      Definição:
        pt: "Passagem subterrânea que permite o deslocamento de pessoas, veículos ou trens através de obstáculos naturais ou urbanos."
        es: "Paso subterráneo que permite que las personas, los vehículos o los trenes se muevan a través de obstáculos naturales o urbanos."
        en: "An underpass that allows people, vehicles, or trains to move through natural or urban obstacles."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Túnel.Acuático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Obras.de.Arte.Especial
      Definição:
        pt: "Passagem subfluvial ou marítima que permite o deslocamento de pessoas, veículos ou trens."
        es: "Paso subfluvial o marítimo que permita el movimiento de personas, vehículos o trenes."
        en: "Subfluvial or maritime passage that allows the movement of people, vehicles or trains."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Edifício.Garagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: Obras.de.Arte.Especial
      Definição:
        pt: "Edificações com qualquer planta, de vários andares, com rampas de acesso ou elevadores destinados ao estacionamento de veículos leves, para circulação em baixa velocidade."
        es: "Edificios de cualquier planta, de varias plantas, con rampas de acceso o ascensores destinados al estacionamiento de vehículos ligeros, para la circulación a baja velocidad."
        en: "Buildings with any floor, with several floors, with access ramps or elevators intended for the parking of light vehicles, for low-speed circulation."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBearing ]"

    - Classe: OAE.Aparelho.Apóio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Tipo de elemento estrutural geralmente utilizado para transmitir as cargas do tabuleiro para o pilone."
        es: "Parte de una obra de arte especial: Un tipo de elemento estructural generalmente utilizado para transmitir las cargas desde la plataforma hasta el pilón."
        en: "Part of a Special Work of Art: A type of structural element generally used to transmit the loads from the deck to the pylon."
      Elementos:
        categoria.revit: "[ OST_BridgeBearings ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Estaca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Estacas de fundação da ponte."
        es: "Parte de una obra de arte especial: pilotes de cimentación de puentes."
        en: "Part of a Special Artwork: Bridge foundation piles."
      Elementos:
        categoria.revit: "[ OST_PierPiles ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Fundação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Blocos de fundação da ponte."
        es: "Parte de una obra de arte especial: bloques de cimentación de puentes."
        en: "Part of a Special Artwork: Bridge Foundation Blocks."
      Elementos:
        categoria.revit: "[ OST_PierCaps ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Encontro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Estrutura de encontro entre a rede viaria e as cabeceiras da ponte. "
        es: "Parte de una obra de arte especial: Estructura donde la red de carreteras se encuentra con las cabezas de los puentes."
        en: "Part of a Special Work of Art: Structure where the road network meets the bridge heads."
      Elementos:
        categoria.revit: "[ OST_ApproachSlabs ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Pilone
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Pilares de sustentação do tabuleiro também denominados Cais."
        es: "Parte de una obra de arte especial: pilares que sostienen la cubierta también llamada muelle."
        en: "Part of a Special Work of Art: Pillars supporting the deck also called Pier."
      Elementos:
        categoria.revit: "[ OST_PierColumns ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Arco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Estrutura de concreto em arco para sustentação da ponte."
        es: "Parte de una obra de arte especial: estructura de hormigón arqueada para soportar el puente."
        en: "Part of a Special Work of Art: Arched concrete structure to support the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeArches ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Torre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Estrutura vertical de concreto acima do tabuleiro para sustentação dos cabos da ponte."
        es: "Parte de una obra de arte especial: Estructura vertical de hormigón sobre el tablero para soportar los cables del puente."
        en: "Part of a Special Work of Art: Vertical concrete structure above the deck to support the bridge cables."
      Elementos:
        categoria.revit: "[ OST_BridgeTowers ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Mastro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Estrutura vertical metálica acima do tabuleiro para sustentação dos cabos da ponte."
        es: "Parte de una obra de arte especial: Estructura metálica vertical sobre el tablero para soportar los cables del puente."
        en: "Part of a Special Work of Art: Vertical metallic structure above the deck to support the bridge cables."
      Elementos:
        categoria.revit: "[ OST_BridgeTowers ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Tabuleiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Segmentos do tabuleiro da ponte. os segmentoss podem ser separados por juntas de construção ou de dilatação."
        es: "Parte de una obra de arte especial: Segmentos del tablero del puente. Los segmentos se pueden separar mediante juntas de construcción o de dilatación."
        en: "Part of a Special Artwork: Segments of the bridge deck. The segments can be separated by construction or expansion joints."
      Elementos:
        categoria.revit: "[ OST_BridgeDecks ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Estai
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Cabos de sustentação de uma ponte estaiada."
        es: "Parte de una obra de arte especial: Cables de soporte de un puente atirantado."
        en: "Part of a Special Work of Art: Support cables of a cable-stayed bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeCables ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Longarina.de.Bordo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Vigas principais no sentido longitudinal no bordo da ponte."
        es: "Parte de una obra de arte especial: vigas principales en dirección longitudinal en el borde del puente."
        en: "Part of a Special Work of Art: Main beams in the longitudinal direction at the edge of the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeGirders ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Longarina.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Vigas principais no sentido longitudinal internas da ponte."
        es: "Parte de una obra de arte especial: vigas principales en la dirección longitudinal dentro del puente."
        en: "Part of a Special Work of Art: Main beams in the longitudinal direction inside the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeGirders ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Transversina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Vigas no sentido transversal da ponte."
        es: "Parte de una obra de arte especial: vigas en la dirección transversal del puente."
        en: "Part of a Special Work of Art: Beams in the transverse direction of the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeFraming ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Contraventamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Contraventamento da ponte."
        es: "Parte de una obra de arte especial: el arriostramiento del puente."
        en: "Part of a Special Artwork: Bracing of the bridge."
      Elementos:
        categoria.revit: "[ OST_BridgeFramingCrossBracing ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Diafragma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Paredes no sentido transversal da ponte."
        es: "Parte de una obra de arte especial: Muros en la dirección transversal del puente."
        en: "Part of a Special Work of Art: Walls in the transverse direction of the bridge."
      Elementos:
        categoria.revit: "[ OST_PierWalls ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Treliça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Treliças da ponte."
        es: "Parte de una obra de arte especial: cerchas de puentes."
        en: "Part of a Special Artwork: Bridge trusses."
      Elementos:
        categoria.revit: "[ OST_BridgeFramingTrusses ]"
        classe.ifc: "[ IfcBridgePart ]"

    - Classe: OAE.Defesa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Elemento de defesa estrutural da obra de Arte Especial."
        es: "Parte de una Obra de Arte Especial: Elemento de defensa estructural de la obra de Arte Especial."
        en: "Part of a Special Work of Art: Element of structural defense of the work of Special Art."
      Elementos:
        categoria.revit: "[ OST_PierWalls ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: OAE.Rolamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Camada de asfalto da faixa de rolamento do tabuleiro."
        es: "Parte de una obra de arte especial: Capa de asfalto de la pista de la carretera de la tabla."
        en: "Part of a Special Work of Art: Asphalt layer of the road track of the deck."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcCourse ]"

    - Classe: OAE.Leito
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Camada de contrapiso da faixa de rolamento do tabuleiro."
        es: "Parte de una obra de arte especial: Capa de subsuelo de la calzada del tablero."
        en: "Part of a Special Work of Art: Subfloor layer of the deck carriageway."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcRoadPart ]"

    - Classe: OAE.Junta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Junta de dilatação viária do tabuleiro."
        es: "Parte de una obra de arte especial: Junta de expansión de carretera de la plataforma."
        en: "Part of a Special Work of Art: Road expansion joint of the deck."
      Elementos:
        categoria.revit: "[ OST_Roads ]"
        classe.ifc: "[ IfcFlowTerminal ]"

    - Classe: OAE.Drenagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Elemento de drenagem d'água na ponte."
        es: "Parte de una obra de arte especial: elemento de drenaje de agua en el puente."
        en: "Part of a Special Work of Art: Water drainage element on the bridge."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSign ]"

    - Classe: OAE.Sinalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Elemento de sinalização tipo placas de informação."
        es: "Parte de una obra de arte especial: placas de información tipo elemento de señalización."
        en: "Part of a Special Work of Art: Signage element type information plates."
      Elementos:
        categoria.revit: "[ OST_Signage ]"
        classe.ifc: "[ IfcLightFixture ]"

    - Classe: OAE.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Rodoviários
        Niv4: OAE.Partes
      Definição:
        pt: "Parte de uma Obra de Arte Especial: Elemento de iluminação tipo poste de luz."
        es: "Parte de una obra de arte especial: elemento de iluminación similar a una farola."
        en: "Part of a Special Artwork: Lamppost-like lighting element."
      Elementos:
        categoria.revit: "[ OST_LightingDevices ]"
        classe.ifc: "[ IfcRailway ]"

    - Classe: Ferrovia.AV
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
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
        Niv2: Infraestruturais
        Niv3: Ferroviários
        Niv4: Ferrovias.Partes
      Definição:
        pt: "Trecho com juntas especiais para acomodar a expansão térmica dos trilhos."
        es: "Sección con juntas especiales para acomodar la expansión térmica de los rieles."
        en: "Section with special joints to accommodate the thermal expansion of the rails."
      Elementos:
        categoria.revit: "[ OST_RailingSystem : OST_RailingSystemBaluster : OST_RailingSystemHandRail : OST_RailingSystemHandRailBracket : OST_RailingSystemHardware : OST_RailingSystemPanel : OST_RailingSystemP[ OST : OST_RailingSystemRail : OST_RailingSystemSegment : OST_RailingSystemTermination ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Farol
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
      Definição:
        pt: "Estrutura flutuante ancorada que serve como uma marca de navegação, para mostrar recifes ou outros perigos."
        es: "Estructura flotante anclada que sirve como marca de navegación, para mostrar arrecifes u otros peligros."
        en: "Anchored floating structure that serves as a navigational mark, to show reefs or other hazards."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment : OST_LightingDevices ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Bóia.de.Navegação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Vias.de.Navegação
      Definição:
        pt: "Elemento de navegação é um elemento construído ativo ou passivo cuja função principal é fornecer navegação."
        es: "Un elemento de navegación es un elemento construido activo o pasivo cuya función principal es proporcionar navegación."
        en: "A navigation element is an active or passive constructed element whose primary function is to provide navigation."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Dispositivo.de.Amarração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Amarrações
      Definição:
        pt: "Sistema de Ligação SafeCom Ship-to-Shore (SSL) é um sistema de comunicação de segurança utilizado para a transferência de líquidos e gases perigosos."
        es: "El sistema de conexión SafeCom Ship-to-Shore (SSL) es un sistema de comunicación de seguridad utilizado para la transferencia de líquidos y gases peligrosos."
        en: "SafeCom Ship-to-Shore (SSL) Connection System is a security communication system used for the transfer of hazardous liquids and gases."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcBuildingStorey ]"

    - Classe: Maré.Alta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Níveis.Portuários
      Definição:
        pt: "Nivel de referência fornecido por levantamento hidrográfico do porto."
        es: "Nivel de referencia obtenido por levantamiento hidrográfico del puerto."
        en: "Reference level provided by hydrographic survey of the port."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Porto.de.Aguas.Profundas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Portos
      Definição:
        pt: "Complexo/instalação para atividades fluviais, que inclui carga, pessoas e armazenagem."
        es: "Complejo/instalación para actividades fluviales, que incluye carga, personas y almacenamiento."
        en: "Complex/facility for river activities, which includes cargo, people and storage."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Quebra.Ondas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Portos.Docas
      Definição:
        pt: "Elemento espacial que engloba uma doca seca flutuante e auxiliares laterais do cais de apoio."
        es: "Elemento espacial que engloba un dique seco flotante y auxiliares de muelle de apoyo lateral."
        en: "Space element that encompasses a floating dry dock and lateral support quay auxiliaries."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcMarinePart ]"

    - Classe: Infra.Portuária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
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
        Niv2: Infraestruturais
        Niv3: Hidroviários
        Niv4: Portos.Zonas
      Definição:
        pt: "Parte espacial da região que representa uma área livre usada para a transferência e movimentação de embarcações."
        es: "Parte espacial de la región que representa un área libre utilizada para la transferencia y el movimiento de buques."
        en: "Spatial part of the region that represents a free area used for the transfer and movement of vessels."
      Elementos:
        categoria.revit: "[ OST_MEPZone : OST_MEPSystemZone : OST_MassZone ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Aeroporto.Internacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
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
        Niv2: Infraestruturais
        Niv3: Aeroportuários
        Niv4: Aeródromos
      Definição:
        pt: "Área destinada exclusivamente ao pouso e decolagem de helicópteros."
        es: "Zona destinada exclusivamente al aterrizaje y despegue de helicópteros."
        en: "Area intended exclusively for helicopter landing and takeoff."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcDistributionSystemWATERSUPPLY ]"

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
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"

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

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: UFRJ
        classe: Código
        Fatos:
          grupo: "Raizes"
          sigla: "UFRJ"
          significado: "Órgão de Ensino Superior"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Órgão de ensino superior"
          descrição: "Órgão de ensino superior"

    - Indivíduo:
        nome: UFRJ.CT
        classe: Código
        Fatos:
          é.pertencente.a: "UFRJ"
          grupo: "Raizes"
          sigla: "UFRJ.CT"
          significado: "Centro de Tecnologia"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Centro de Tecnologia"
          descrição: "Centro de Tecnologia"

    - Indivíduo:
        nome: UFRJ.1
        classe: Código
        Fatos:
          é.pertencente.a: "UFRJ"
          grupo: "Localização na UFRJ"
          sigla: "UFRJ.1"
          significado: "Campus Cidade Universitária"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Campus Cidade Universitária"
          descrição: "Campus Cidade Universitária da UFRJ"

    - Indivíduo:
        nome: UFRJ.2
        classe: Código
        Fatos:
          é.pertencente.a: "UFRJ"
          grupo: "Localização na UFRJ"
          sigla: "UFRJ.2"
          significado: "Campus Macaé"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Campus Macaé"
          descrição: "Campus Macaé da UFRJ"

    - Indivíduo:
        nome: UFRJ.3
        classe: Código
        Fatos:
          é.pertencente.a: "UFRJ"
          grupo: "Localização na UFRJ"
          sigla: "UFRJ.3"
          significado: "Campus Praia Vemelha"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Campus Praia Vemelha"
          descrição: "Campus Praia Vemelha da UFRJ"

    - Indivíduo:
        nome: UFRJ.4
        classe: Código
        Fatos:
          é.pertencente.a: "UFRJ"
          grupo: "Localização na UFRJ"
          sigla: "UFRJ.4"
          significado: "Campus Centro"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Campus Centro"
          descrição: "Campus Centro da UFRJ"

    - Indivíduo:
        nome: A
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "A"
          significado: "Bloco A"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco A"
          descrição: "Bloco A do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: AB
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "AB"
          significado: "Bloco Ab"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco AB"
          descrição: "Bloco AB do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: ABC
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "ABC"
          significado: "Bloco Abc"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco ABC"
          descrição: "Bloco ABC do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: B
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "B"
          significado: "Bloco B"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco B"
          descrição: "Bloco B do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: C
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "C"
          significado: "Bloco C"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco C"
          descrição: "Bloco C do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: D
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "D"
          significado: "Bloco D"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco D"
          descrição: "Bloco D do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: E
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "E"
          significado: "Bloco E"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco E"
          descrição: "Bloco E do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: F
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "F"
          significado: "Bloco F"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco F"
          descrição: "Bloco F do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: G
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "G"
          significado: "Bloco G"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco G"
          descrição: "Bloco G do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: H
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "H"
          significado: "Bloco H"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco H"
          descrição: "Bloco H do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: I
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "I"
          significado: "Bloco I"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco I"
          descrição: "Bloco I do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: J
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "J"
          significado: "Bloco J"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco J"
          descrição: "Bloco J do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: K
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "K"
          significado: "Bloco K"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco K"
          descrição: "Bloco K do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: L
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "L"
          significado: "Bloco L"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco L"
          descrição: "Bloco L do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: M
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "M"
          significado: "Bloco M"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco M"
          descrição: "Bloco M do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: N
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "N"
          significado: "Bloco N"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco N"
          descrição: "Bloco N do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: O
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "O"
          significado: "Bloco O"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco O"
          descrição: "Bloco O do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: P
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "P"
          significado: "Bloco P"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco P"
          descrição: "Bloco P do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: Q
        classe: Código.N2
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Localização no Centro de Tecnologia"
          sigla: "Q"
          significado: "Bloco Q"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Bloco Q"
          descrição: "Bloco Q do Centro de Tecnologia da UFRJ"

    - Indivíduo:
        nome: ARQ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "ARQ"
          significado: "Projeto de Arquitetura"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.11"
          parâmetro: "Projeto de arquitetura"
          descrição: "Projeto de arquitetura"

    - Indivíduo:
        nome: AVA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "AVA"
          significado: "Projeto de Avac"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.17"
          parâmetro: "Projeto de AVAC"
          descrição: "Projeto de AVAC"

    - Indivíduo:
        nome: ELE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "ELE"
          significado: "Projeto de Elétrica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.21"
          parâmetro: "Projeto de elétrica"
          descrição: "Projeto de elétrica"

    - Indivíduo:
        nome: EST
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "EST"
          significado: "Projeto de Estruturas"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.14"
          parâmetro: "Projeto de estruturas"
          descrição: "Projeto de estruturas"

    - Indivíduo:
        nome: GAS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "GAS"
          significado: "Projeto de Gases"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.24.11"
          parâmetro: "Projeto de gases"
          descrição: "Projeto de gases"

    - Indivíduo:
        nome: GEO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "GEO"
          significado: "Projeto de Geotécnica e Topografia"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.11.11"
          parâmetro: "Projeto de geotécnica e topografia"
          descrição: "Projeto de geotécnica e topografia"

    - Indivíduo:
        nome: HID
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "HID"
          significado: "Projeto de Hidráulica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.24.11"
          parâmetro: "Projeto de hidráulica"
          descrição: "Projeto de hidráulica"

    - Indivíduo:
        nome: ILU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "ILU"
          significado: "Projeto de Luminotécnica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31"
          parâmetro: "Projeto de luminotécnica"
          descrição: "Projeto de luminotécnica"

    - Indivíduo:
        nome: INC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "INC"
          significado: "Projeto de Incêndio"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.17.21"
          parâmetro: "Projeto de incêndio"
          descrição: "Projeto de incêndio"

    - Indivíduo:
        nome: MEC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "MEC"
          significado: "Projeto de Mecânica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.17"
          parâmetro: "Projeto de mecânica"
          descrição: "Projeto de mecânica"

    - Indivíduo:
        nome: PAI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "PAI"
          significado: "Projeto de Paisagismo"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.21"
          parâmetro: "Projeto de paisagismo"
          descrição: "Projeto de paisagismo"

    - Indivíduo:
        nome: PLU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "PLU"
          significado: "Projeto de Águas Pluviais"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.24.11"
          parâmetro: "Projeto de águas pluviais"
          descrição: "Projeto de águas pluviais"

    - Indivíduo:
        nome: SOM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Disciplinas"
          sigla: "SOM"
          significado: "Projeto de Som e Acústica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "1D.21.31.99.11"
          parâmetro: "Projeto de som e acústica"
          descrição: "Projeto de som e acústica"

    - Indivíduo:
        nome: DVS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturantes"
          sigla: "DVS"
          significado: "Divisa do Lote"
          categoria.revit: "OST_SiteProperty , OST_SitePropertyLineSegment"
          classe.ifc: "IfcVirtualElement"
          código.abnt: "-"
          descrição: "Divisa do Lote"

    - Indivíduo:
        nome: EIX
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturantes"
          sigla: "EIX"
          significado: "Eixo Estrutural"
          categoria.revit: "OST_Grids"
          classe.ifc: "IfcGrid"
          código.abnt: "-"
          descrição: "Eixo Estrutural"

    - Indivíduo:
        nome: PAV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturantes"
          sigla: "PAV"
          significado: "Andar Pavimento"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Pavimento"

    - Indivíduo:
        nome: ACO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "ACO"
          significado: "Andar de Cobertura"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar de Cobertura"

    - Indivíduo:
        nome: AMZ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "AMZ"
          significado: "Andar Mezanino"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Mezanino"

    - Indivíduo:
        nome: PLT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "PLT"
          significado: "Andar Piloti do CT"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Piloti do CT"

    - Indivíduo:
        nome: SSO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "SSO"
          significado: "Andar Subsolo"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Subsolo"

    - Indivíduo:
        nome: TER
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "TER"
          significado: "Andar Térreo"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Térreo"

    - Indivíduo:
        nome: TIP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "TIP"
          significado: "Andar Tipo"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Tipo"

    - Indivíduo:
        nome: TEC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "TEC"
          significado: "Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "Andar Técnico"

    - Indivíduo:
        nome: 1AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "1AN"
          significado: "1° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "1° Andar"

    - Indivíduo:
        nome: 2AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "2AN"
          significado: "2° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "2° Andar"

    - Indivíduo:
        nome: 3AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "3AN"
          significado: "3° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "3° Andar"

    - Indivíduo:
        nome: 4AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "4AN"
          significado: "4° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "4° Andar"

    - Indivíduo:
        nome: 5AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "5AN"
          significado: "5° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "5° Andar"

    - Indivíduo:
        nome: 6AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "6AN"
          significado: "6° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "6° Andar"

    - Indivíduo:
        nome: 7AN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "7AN"
          significado: "7° Andar"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "7° Andar"

    - Indivíduo:
        nome: 1TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "1TE"
          significado: "1° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "1° Andar Técnico"

    - Indivíduo:
        nome: 2TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "2TE"
          significado: "2° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "2° Andar Técnico"

    - Indivíduo:
        nome: 3TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "3TE"
          significado: "3° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "3° Andar Técnico"

    - Indivíduo:
        nome: 4TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "4TE"
          significado: "4° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "4° Andar Técnico"

    - Indivíduo:
        nome: 5TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "5TE"
          significado: "5° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "5° Andar Técnico"

    - Indivíduo:
        nome: 6TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "6TE"
          significado: "6° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "6° Andar Técnico"

    - Indivíduo:
        nome: 7TE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de pavimentos do CT"
          sigla: "7TE"
          significado: "7° Andar Técnico"
          categoria.revit: "OST_Levels"
          classe.ifc: "IfcBuildingStorey"
          código.abnt: "-"
          descrição: "7° Andar Técnico"

    - Indivíduo:
        nome: AMB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos espaciais"
          sigla: "AMB"
          significado: "Ambiente"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Ambiente"

    - Indivíduo:
        nome: ARE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos espaciais"
          sigla: "ARE"
          significado: "Area"
          categoria.revit: "OST_Areas"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Area"

    - Indivíduo:
        nome: ESP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos espaciais"
          sigla: "ESP"
          significado: "Espaço"
          categoria.revit: "OST_MEPSpaces"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Espaço"

    - Indivíduo:
        nome: ZOA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos espaciais"
          sigla: "ZOA"
          significado: "Zona Ambiental"
          categoria.revit: "OST_MEPZone"
          classe.ifc: "IfcSpatialZone"
          código.abnt: "-"
          descrição: "Zona Ambiental"

    - Indivíduo:
        nome: ZOE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos espaciais"
          sigla: "ZOE"
          significado: "Zona de Equipamentos"
          categoria.revit: "OST_ZoneEquipment"
          classe.ifc: "IfcSpatialZone"
          código.abnt: "-"
          descrição: "Zona de Equipamentos"

    - Indivíduo:
        nome: ZOS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos espaciais"
          sigla: "ZOS"
          significado: "Zona de Sistemas"
          categoria.revit: "OST_MEPSystemZone"
          classe.ifc: "IfcSpatialZone"
          código.abnt: "-"
          descrição: "Zona de Sistemas"

    - Indivíduo:
        nome: AES
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "AES"
          significado: "Alvenaria Estrutural"
          categoria.revit: "OST_Walls"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Alvenaria Estrutural"

    - Indivíduo:
        nome: CIN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "CIN"
          significado: "Cinta"
          categoria.revit: "OST_StructuralFramming"
          classe.ifc: "IfcBeam"
          código.abnt: "-"
          descrição: "Cinta"

    - Indivíduo:
        nome: COL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "COL"
          significado: "Coluna"
          categoria.revit: "OST_StructuralColumns , OST_Columns"
          classe.ifc: "IfcColumn"
          código.abnt: "-"
          descrição: "Coluna"

    - Indivíduo:
        nome: ETC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "ETC"
          significado: "Estaca"
          categoria.revit: "OST_StructuralFoundation"
          classe.ifc: "IfcPile"
          código.abnt: "-"
          descrição: "Estaca"

    - Indivíduo:
        nome: FUN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "FUN"
          significado: "Fundação"
          categoria.revit: "OST_StructuralFoundation"
          classe.ifc: "IfcCaissonFoundation , IfcDeepFoundation , IfcFooting"
          código.abnt: "-"
          descrição: "Fundação"

    - Indivíduo:
        nome: JDI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "JDI"
          significado: "Junta de Dilatação"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          descrição: "Junta de Dilatação"

    - Indivíduo:
        nome: JUN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "JUN"
          significado: "Junta"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          descrição: "Junta"

    - Indivíduo:
        nome: LAJ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "LAJ"
          significado: "Laje"
          categoria.revit: "OST_Floors"
          classe.ifc: "IfcSlab"
          código.abnt: "-"
          descrição: "Laje"

    - Indivíduo:
        nome: PIL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "PIL"
          significado: "Pilar"
          categoria.revit: "OST_StructuralColumns , OST_Columns"
          classe.ifc: "IfcColumn"
          código.abnt: "-"
          descrição: "Pilar"

    - Indivíduo:
        nome: PTE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "PTE"
          significado: "Ponte"
          categoria.revit: "OST_StructuralColumns , OST_StructuralFraming"
          classe.ifc: "IfcColumn , IfcBeam"
          código.abnt: "-"
          descrição: "Ponte"

    - Indivíduo:
        nome: TBZ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "TBZ"
          significado: "Banzo de Treliça"
          categoria.revit: "OST_StructuralTruss , OST_HorizontalBracing , OST_VerticalBracing"
          classe.ifc: "IfcElementAssemblyTRUSS , IfcMemberBRACE"
          código.abnt: "-"
          descrição: "Banzo de Treliça"

    - Indivíduo:
        nome: TDI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "TDI"
          significado: "Diagonal de Treliça"
          categoria.revit: "OST_StructuralTruss , OST_HorizontalBracing , OST_VerticalBracing"
          classe.ifc: "IfcElementAssemblyTRUSS , IfcMemberBRACE"
          código.abnt: "-"
          descrição: "Diagonal de Treliça"

    - Indivíduo:
        nome: TMO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "TMO"
          significado: "Montante de Treliça"
          categoria.revit: "OST_StructuralTruss , OST_HorizontalBracing , OST_VerticalBracing"
          classe.ifc: "IfcElementAssemblyTRUSS , IfcMemberBRACE"
          código.abnt: "-"
          descrição: "Montante de Treliça"

    - Indivíduo:
        nome: TRE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "TRE"
          significado: "Treliça Espacial"
          categoria.revit: "OST_StructuralTruss , OST_HorizontalBracing , OST_VerticalBracing"
          classe.ifc: "IfcElementAssemblyTRUSS , IfcMemberBRACE"
          código.abnt: "-"
          descrição: "Treliça Espacial"

    - Indivíduo:
        nome: TRP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "TRP"
          significado: "Treliça Plana"
          categoria.revit: "OST_StructuralTruss , OST_HorizontalBracing , OST_VerticalBracing"
          classe.ifc: "IfcElementAssemblyTRUSS , IfcMemberBRACE"
          código.abnt: "-"
          descrição: "Treliça Plana"

    - Indivíduo:
        nome: VIG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais"
          sigla: "VIG"
          significado: "Viga"
          categoria.revit: "OST_StructuralFramming"
          classe.ifc: "IfcBeam"
          código.abnt: "-"
          descrição: "Viga"

    - Indivíduo:
        nome: BAE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais armaduras"
          sigla: "BAE"
          significado: "Barra de Estribo"
          categoria.revit: "OST_Rebar"
          classe.ifc: "IfcReinforcingBar"
          código.abnt: "-"
          descrição: "Barra de Estribo"

    - Indivíduo:
        nome: BAV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos estruturais armaduras"
          sigla: "BAV"
          significado: "Barra de Vergalhão"
          categoria.revit: "OST_Rebar"
          classe.ifc: "IfcReinforcingBar"
          código.abnt: "-"
          descrição: "Barra de Vergalhão"

    - Indivíduo:
        nome: ALV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "ALV"
          significado: "Alvenaria Arquitetura"
          categoria.revit: "OST_Walls"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Alvenaria Arquitetura"

    - Indivíduo:
        nome: BOX
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "BOX"
          significado: "Boxes"
          categoria.revit: "OST_Walls"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Boxes"

    - Indivíduo:
        nome: BRI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "BRI"
          significado: "Brise"
          categoria.revit: "OST_Curtain_Systems , OST_CurtainWallPanels ,  OST_CurtainWallMullions"
          classe.ifc: "IfcShadingDeviceSHUTTER"
          código.abnt: "-"
          descrição: "Brise"

    - Indivíduo:
        nome: CBO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "CBO"
          significado: "Cobogô"
          categoria.revit: "OST_Walls"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Cobogô"

    - Indivíduo:
        nome: COB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "COB"
          significado: "Cobertura"
          categoria.revit: "OST_Floors , OST_Roofs"
          classe.ifc: "IfcCoveringFLOORING"
          código.abnt: "-"
          descrição: "Cobertura"

    - Indivíduo:
        nome: CPI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "CPI"
          significado: "Contrapiso"
          categoria.revit: "OST_FloorsSubstrate , OST_Parts"
          classe.ifc: "IfcCoveringFLOORING"
          código.abnt: "-"
          descrição: "Contrapiso"

    - Indivíduo:
        nome: DIV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "DIV"
          significado: "Divisória"
          categoria.revit: "OST_Walls"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Divisória"

    - Indivíduo:
        nome: EBO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "EBO"
          significado: "Emboço"
          categoria.revit: "OST_WallsSubstrate , OST_Parts"
          classe.ifc: "IfcCoveringTOPPING"
          código.abnt: "-"
          descrição: "Emboço"

    - Indivíduo:
        nome: FAC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "FAC"
          significado: "Fachada"
          categoria.revit: "OST_Walls"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Fachada"

    - Indivíduo:
        nome: FOR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "FOR"
          significado: "Forro"
          categoria.revit: "OST_Ceilings"
          classe.ifc: "IfcCovering"
          código.abnt: "-"
          descrição: "Forro"

    - Indivíduo:
        nome: GRD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "GRD"
          significado: "Grade"
          categoria.revit: "OST_Curtain_Systems , OST_CurtainWallPanels ,  OST_CurtainWallMullions"
          classe.ifc: "-"
          código.abnt: "-"
          descrição: "Grade"

    - Indivíduo:
        nome: JAN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "JAN"
          significado: "Janela"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Janela"

    - Indivíduo:
        nome: NCL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "NCL"
          significado: "Núcleo Da Parede"
          categoria.revit: "OST_WallCoreLayer , OST_Parts"
          classe.ifc: "IfcWall"
          código.abnt: "-"
          descrição: "Núcleo Da Parede"

    - Indivíduo:
        nome: PCA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "PCA"
          significado: "Piso de Calçada"
          categoria.revit: "OST_Floors"
          classe.ifc: "IfcSlab"
          código.abnt: "-"
          descrição: "Piso de Calçada"

    - Indivíduo:
        nome: PIS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "PIS"
          significado: "Piso Acabado"
          categoria.revit: "OST_FloorsFinish1 , OST_FloorsFinish2 , OST_Parts"
          classe.ifc: "IfcCoveringFLOORING"
          código.abnt: "-"
          descrição: "Piso Acabado"

    - Indivíduo:
        nome: PLA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "PLA"
          significado: "Placa Ou Painel"
          categoria.revit: "OST_Curtain_Systems , OST_CurtainWallPanels ,  OST_CurtainWallMullions"
          classe.ifc: "-"
          código.abnt: "-"
          descrição: "Placa Ou Painel"

    - Indivíduo:
        nome: POR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "POR"
          significado: "Porta"
          categoria.revit: "OST_Doors"
          classe.ifc: "IfcDoor"
          código.abnt: "-"
          descrição: "Porta"

    - Indivíduo:
        nome: REB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "REB"
          significado: "Reboco"
          categoria.revit: "OST_WallsSubstrate , OST_Parts"
          classe.ifc: "IfcCoveringTOPPING"
          código.abnt: "-"
          descrição: "Reboco"

    - Indivíduo:
        nome: ROD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "ROD"
          significado: "Rodapé"
          categoria.revit: "-"
          classe.ifc: "IfcCoveringFLOORING"
          código.abnt: "-"
          descrição: "Rodapé"

    - Indivíduo:
        nome: ROM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "ROM"
          significado: "Rodamédio"
          categoria.revit: "-"
          classe.ifc: "IfcCoveringCLADDING"
          código.abnt: "-"
          descrição: "Rodamédio"

    - Indivíduo:
        nome: SAC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "SAC"
          significado: "Sanca"
          categoria.revit: "-"
          classe.ifc: "IfcCoveringSKIRTINGBOARD"
          código.abnt: "-"
          descrição: "Sanca"

    - Indivíduo:
        nome: TET
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "TET"
          significado: "Teto"
          categoria.revit: "OST_Ceilings , OST_CeilingsSubstrate , OST_Parts"
          classe.ifc: "IfcCovering"
          código.abnt: "-"
          descrição: "Teto"

    - Indivíduo:
        nome: VZA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de arquitetura"
          sigla: "VZA"
          significado: "Veneziana"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Veneziana"

    - Indivíduo:
        nome: BAN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "BAN"
          significado: "Bancada"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Bancada"

    - Indivíduo:
        nome: ASC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Escadas Rampas e Elevadores"
          sigla: "ASC"
          significado: "Elevador"
          categoria.revit: "OST_VerticalCirculation"
          classe.ifc: "IfcTransportElementELEVATOR"
          código.abnt: "-"
          descrição: "Elevador"

    - Indivíduo:
        nome: CMA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Escadas Rampas e Elevadores"
          sigla: "CMA"
          significado: "Corrimão"
          categoria.revit: "OST_Railings"
          classe.ifc: "IfcRailing"
          código.abnt: "-"
          descrição: "Corrimão"

    - Indivíduo:
        nome: ESC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Escadas Rampas e Elevadores"
          sigla: "ESC"
          significado: "Escada"
          categoria.revit: "OST_Stairs"
          classe.ifc: "IfcStair"
          código.abnt: "-"
          descrição: "Escada"

    - Indivíduo:
        nome: GCO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Escadas Rampas e Elevadores"
          sigla: "GCO"
          significado: "Guardacorpo"
          categoria.revit: "OST_Railings"
          classe.ifc: "IfcRailing"
          código.abnt: "-"
          descrição: "Guardacorpo"

    - Indivíduo:
        nome: RAM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Escadas Rampas e Elevadores"
          sigla: "RAM"
          significado: "Rampa"
          categoria.revit: "OST_Ramps"
          classe.ifc: "IfcRamp"
          código.abnt: "-"
          descrição: "Rampa"

    - Indivíduo:
        nome: BID
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "BID"
          significado: "Bidet"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Bidet"

    - Indivíduo:
        nome: CHU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "CHU"
          significado: "Chuveiro"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Chuveiro"

    - Indivíduo:
        nome: CUB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "CUB"
          significado: "Cuba"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Cuba"

    - Indivíduo:
        nome: DCH
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "DCH"
          significado: "Ducha"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Ducha"

    - Indivíduo:
        nome: DIS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "DIS"
          significado: "Dispositivo"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Dispositivo"

    - Indivíduo:
        nome: EQS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "EQS"
          significado: "Equipamento Sanitário"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Equipamento Sanitário"

    - Indivíduo:
        nome: EQI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "EQI"
          significado: "Equipamento de Incêndio"
          categoria.revit: "OST_SecurityDevices , OST_Sprinklers"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Equipamento de Incêndio"

    - Indivíduo:
        nome: FER
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "FER"
          significado: "Ferragem"
          categoria.revit: "OST_Entourage"
          classe.ifc: "IfcDiscreteAccessory"
          código.abnt: "-"
          descrição: "Ferragem"

    - Indivíduo:
        nome: LAV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "LAV"
          significado: "Lavatório"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Lavatório"

    - Indivíduo:
        nome: MIC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "MIC"
          significado: "Mictório"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Mictório"

    - Indivíduo:
        nome: MIS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "MIS"
          significado: "Misturador"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Misturador"

    - Indivíduo:
        nome: PIA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "PIA"
          significado: "Pia de Água"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Pia de Água"

    - Indivíduo:
        nome: SAN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "SAN"
          significado: "Sanitário"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Sanitário"

    - Indivíduo:
        nome: TAN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "TAN"
          significado: "Tanque"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Tanque"

    - Indivíduo:
        nome: VAS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "VAS"
          significado: "Vaso Sanitário"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          descrição: "Vaso Sanitário"

    - Indivíduo:
        nome: SPK
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "SPK"
          significado: "Sprinkler"
          categoria.revit: "OST_Sprinklers"
          classe.ifc: "IfcDiscreteAccessory"
          código.abnt: "-"
          descrição: "Sprinkler"

    - Indivíduo:
        nome: XTI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "XTI"
          significado: "Extintor de Incêndio"
          categoria.revit: "OST_SecurityDevices"
          classe.ifc: "IfcDiscreteAccessory"
          código.abnt: "-"
          descrição: "Extintor de Incêndio"

    - Indivíduo:
        nome: VEG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "VEG"
          significado: "Vegetação"
          categoria.revit: "OST_Planting"
          classe.ifc: "IfcGeographicElement"
          código.abnt: "3E.02.12"
          descrição: "Vegetação"

    - Indivíduo:
        nome: VEI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de equipamentos"
          sigla: "VEI"
          significado: "Veículo"
          categoria.revit: "OST_Entourage"
          classe.ifc: "IfcVehicle"
          código.abnt: "-"
          descrição: "Veículo"

    - Indivíduo:
        nome: MAR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MAR"
          significado: "Armário"
          categoria.revit: "OST_Furniture , OST_Casework"
          classe.ifc: "IfcFurniture, IfcFurnitureFILECABINET"
          código.abnt: "-"
          descrição: "Armário"

    - Indivíduo:
        nome: MCA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MCA"
          significado: "Cama"
          categoria.revit: "OST_Furniture"
          classe.ifc: "IfcFurniture"
          código.abnt: "-"
          descrição: "Cama"

    - Indivíduo:
        nome: MOC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MOC"
          significado: "Cadeira"
          categoria.revit: "OST_Furniture"
          classe.ifc: "IfcFurniture"
          código.abnt: "-"
          descrição: "Cadeira"

    - Indivíduo:
        nome: MEQ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MEQ"
          significado: "Equipamento de Mobiliário"
          categoria.revit: "OST_Furniture"
          classe.ifc: "IfcFurniture"
          código.abnt: "-"
          descrição: "Equipamento de Mobiliário"

    - Indivíduo:
        nome: MME
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MME"
          significado: "Mesa"
          categoria.revit: "OST_Furniture"
          classe.ifc: "IfcFurniture"
          código.abnt: "-"
          descrição: "Mesa"

    - Indivíduo:
        nome: MGE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MGE"
          significado: "Mobília Geral"
          categoria.revit: "OST_Furniture"
          classe.ifc: "IfcFurniture"
          código.abnt: "-"
          descrição: "Mobília Geral"

    - Indivíduo:
        nome: MSO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de mobiliários"
          sigla: "MSO"
          significado: "Sofá"
          categoria.revit: "OST_Furniture"
          classe.ifc: "IfcFurniture"
          código.abnt: "-"
          descrição: "Sofá"

    - Indivíduo:
        nome: ALM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "ALM"
          significado: "Alarme"
          categoria.revit: "OST_LightingDevices , OST_LightingFixtures, OST_SecurityDevices"
          classe.ifc: "IfcLamp , IfcLightFixture"
          código.abnt: "-"
          descrição: "Alarme"

    - Indivíduo:
        nome: CAM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "CAM"
          significado: "Campainha"
          categoria.revit: "OST_FireAlarmDevices , OST_ElectricalFixtures"
          classe.ifc: "IfcAlarm"
          código.abnt: "-"
          descrição: "Campainha"

    - Indivíduo:
        nome: CNX
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "CNX"
          significado: "Conexão"
          categoria.revit: "OST_PipeSegment , OST_PipeFitting , OST_PipeConnections , OST_PipeCurves , OST_PipeAccessory , OST_PipeSchedules"
          classe.ifc: "IfcPipeSegment , IfcPipeFitting"
          código.abnt: "3E.42"
          descrição: "Conexão"

    - Indivíduo:
        nome: DUT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "DUT"
          significado: "Duto de Avac"
          categoria.revit: "OST_DuctFitting , OST_DuctInsulations, OST_DuctCurves , OST_FlexDuctCurves , OST_DuctTerminal"
          classe.ifc: "IfcDuctSegment , IfcDuctFitting , IfcDuctSilencer"
          código.abnt: "-"
          descrição: "Duto de Avac"

    - Indivíduo:
        nome: ITE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "ITE"
          significado: "Conduite"
          categoria.revit: "OST_Conduit , OST_ConduitFitting , OST_CableTray , OST_CableTrayFitting"
          classe.ifc: "IfcCableSegment , IfcCableFitting"
          código.abnt: "-"
          descrição: "Conduite"

    - Indivíduo:
        nome: LHA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "LHA"
          significado: "Calha"
          categoria.revit: "OST_PipeSegment , OST_PipeFitting"
          classe.ifc: "IfcCableCarrierSegment , IfcCableCarrierFitting"
          código.abnt: "-"
          descrição: "Calha"

    - Indivíduo:
        nome: LUM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "LUM"
          significado: "Luminária"
          categoria.revit: "OST_LightingDevices"
          classe.ifc: "IfcLightFixture"
          código.abnt: "-"
          descrição: "Luminária"

    - Indivíduo:
        nome: QFO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "QFO"
          significado: "Quadro de Força"
          categoria.revit: "OST_ElectricalFixtures , OST_ElectricalConnector , OST_ElectricalPowerSource , OST_ElectricalEquipment"
          classe.ifc: "IfcDistributionBoard"
          código.abnt: "-"
          descrição: "Quadro de Força"

    - Indivíduo:
        nome: QLU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "QLU"
          significado: "Quadro de Luz"
          categoria.revit: "OST_ElectricalFixtures , OST_ElectricalConnector , OST_ElectricalPowerSource , OST_ElectricalEquipment"
          classe.ifc: "IfcDistributionBoard"
          código.abnt: "-"
          descrição: "Quadro de Luz"

    - Indivíduo:
        nome: RUP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "RUP"
          significado: "Interruptor"
          categoria.revit: "OST_LightingFixtures , OST_ElectricalConnector"
          classe.ifc: "IfcSwitchingDeviceSTARTER"
          código.abnt: "-"
          descrição: "Interruptor"

    - Indivíduo:
        nome: SAU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "SAU"
          significado: "Equipamento de Saúde"
          categoria.revit: "OST_MedicalEquipment , OST_NurseCallDevices"
          classe.ifc: "IfcMedicalDevice"
          código.abnt: "-"
          descrição: "Equipamento de Saúde"

    - Indivíduo:
        nome: TOM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "TOM"
          significado: "Tomada"
          categoria.revit: "OST_ElectricalFixtures , OST_ElectricalConnector , OST_ElectricalPowerSource"
          classe.ifc: "IfcOutlet"
          código.abnt: "-"
          descrição: "Tomada"

    - Indivíduo:
        nome: TUB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "TUB"
          significado: "Tubulação"
          categoria.revit: "OST_PipeSegments"
          classe.ifc: "IfcPipeSegmentFLEXIBLESEGMENT, IfcPipeSegmentRIGIDSEGMENT"
          código.abnt: "-"
          descrição: "Tubulação"

    - Indivíduo:
        nome: VAL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos de sistemas, tubulações e dutos"
          sigla: "VAL"
          significado: "Válvula"
          categoria.revit: "OST_PipeFitting"
          classe.ifc: "IfcValve"
          código.abnt: "-"
          descrição: "Válvula"

    - Indivíduo:
        nome: CIR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "CIR"
          significado: "Circular"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "CIR"
          descrição: "Circular"

    - Indivíduo:
        nome: DUA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "DUA"
          significado: "Dupla Assimétrica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DUA"
          descrição: "Dupla Assimétrica"

    - Indivíduo:
        nome: DUP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "DUP"
          significado: "Dupla Simétrica"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DUP"
          descrição: "Dupla Simétrica"

    - Indivíduo:
        nome: EML
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "EML"
          significado: "Em Forma de L"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "EML"
          descrição: "Em Forma de L"

    - Indivíduo:
        nome: EMU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "EMU"
          significado: "Em Forma de U"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "EMU"
          descrição: "Em Forma de U"

    - Indivíduo:
        nome: LIN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "LIN"
          significado: "Lineal"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "LIN"
          descrição: "Lineal"

    - Indivíduo:
        nome: OVA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "OVA"
          significado: "Oval Assimétrico"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "OVA"
          descrição: "Oval Assimétrico"

    - Indivíduo:
        nome: OVS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "OVS"
          significado: "Oval Simétrico"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "OVS"
          descrição: "Oval Simétrico"

    - Indivíduo:
        nome: PRF
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "PRF"
          significado: "Perfil"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PRF"
          descrição: "Perfil"

    - Indivíduo:
        nome: QUA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "QUA"
          significado: "Quadrada"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "QUA"
          descrição: "Quadrada"

    - Indivíduo:
        nome: RET
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica formal"
          sigla: "RET"
          significado: "Retangular"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "RET"
          descrição: "Retangular"

    - Indivíduo:
        nome: ABA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ABA"
          significado: "Proteção Antibala"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ABA"
          descrição: "Proteção Antibala"

    - Indivíduo:
        nome: ACI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ACI"
          significado: "Para Ácidos"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ACI"
          descrição: "Para Ácidos"

    - Indivíduo:
        nome: ACU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ACU"
          significado: "Acústico"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ACU"
          descrição: "Acústico"

    - Indivíduo:
        nome: ADU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ADU"
          significado: "Para Adulto"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ADU"
          descrição: "Para Adulto"

    - Indivíduo:
        nome: AFQ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "AFQ"
          significado: "Água Fria e Quente"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "AFQ"
          descrição: "Água Fria e Quente"

    - Indivíduo:
        nome: AFR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "AFR"
          significado: "Água Fria"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "AFR"
          descrição: "Água Fria"

    - Indivíduo:
        nome: ALA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ALA"
          significado: "Alambrado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ALA"
          descrição: "Alambrado"

    - Indivíduo:
        nome: AQU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "AQU"
          significado: "Água Quente"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "AQU"
          descrição: "Água Quente"

    - Indivíduo:
        nome: AUT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "AUT"
          significado: "Automático"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "AUT"
          descrição: "Automático"

    - Indivíduo:
        nome: APO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "APO"
          significado: "De Apóio"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "APO"
          descrição: "De Apóio"

    - Indivíduo:
        nome: BAS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "BAS"
          significado: "Basculante"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "BAS"
          descrição: "Basculante"

    - Indivíduo:
        nome: BLI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "BLI"
          significado: "Blindado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "BLI"
          descrição: "Blindado"

    - Indivíduo:
        nome: CEG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "CEG"
          significado: "Cega"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "CEG"
          descrição: "Cega"

    - Indivíduo:
        nome: CNT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "CNT"
          significado: "De Canto"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "CNT"
          descrição: "De Canto"

    - Indivíduo:
        nome: COV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "COV"
          significado: "Convencional"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "COV"
          descrição: "Convencional"

    - Indivíduo:
        nome: CRI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "CRI"
          significado: "Para Criança"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "CRI"
          descrição: "Para Criança"

    - Indivíduo:
        nome: DEC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "DEC"
          significado: "Decorativa"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DEC"
          descrição: "Decorativa"

    - Indivíduo:
        nome: DEZ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "DEZ"
          significado: "Deslizante"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DEZ"
          descrição: "Deslizante"

    - Indivíduo:
        nome: DIL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "DIL"
          significado: "Dilatação"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DIL"
          descrição: "Dilatação"

    - Indivíduo:
        nome: DEX
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "DEX"
          significado: "Densidade X"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DEX"
          descrição: "Densidade X"

    - Indivíduo:
        nome: DPE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "DPE"
          significado: "De Pé"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DPE"
          descrição: "De Pé"

    - Indivíduo:
        nome: DYW
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "DYW"
          significado: "Drywall"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "DYW"
          descrição: "Drywall"

    - Indivíduo:
        nome: EMB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "EMB"
          significado: "Embutir"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "EMB"
          descrição: "Embutir"

    - Indivíduo:
        nome: EME
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "EME"
          significado: "Emergência"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "EME"
          descrição: "Emergência"

    - Indivíduo:
        nome: FUR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "FUR"
          significado: "Furada"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "FUR"
          descrição: "Furada"

    - Indivíduo:
        nome: GUI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "GUI"
          significado: "Guilhotina"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "GUI"
          descrição: "Guilhotina"

    - Indivíduo:
        nome: H2O
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "H2O"
          significado: "Para Água"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "H2O"
          descrição: "Para Água"

    - Indivíduo:
        nome: IES
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "IES"
          significado: "Iluminação Especial"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "IES"
          descrição: "Iluminação Especial"

    - Indivíduo:
        nome: IGE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "IGE"
          significado: "Iluminação Geral"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "IGE"
          descrição: "Iluminação Geral"

    - Indivíduo:
        nome: ISO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ISO"
          significado: "Isolado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ISO"
          descrição: "Isolado"

    - Indivíduo:
        nome: MAN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "MAN"
          significado: "Manual"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "MAN"
          descrição: "Manual"

    - Indivíduo:
        nome: MEN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "MEN"
          significado: "Mensula"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "MEN"
          descrição: "Mensula"

    - Indivíduo:
        nome: COM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "COM"
          significado: "Monocomando"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "COM"
          descrição: "Monocomando"

    - Indivíduo:
        nome: MST
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "MST"
          significado: "Mestra"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "MST"
          descrição: "Mestra"

    - Indivíduo:
        nome: ORI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ORI"
          significado: "Acessório"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ORI"
          descrição: "Acessório"

    - Indivíduo:
        nome: ORN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "ORN"
          significado: "Ornamental"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ORN"
          descrição: "Ornamental"

    - Indivíduo:
        nome: PCF
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "PCF"
          significado: "Porta Corta Fogo"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PCF"
          descrição: "Porta Corta Fogo"

    - Indivíduo:
        nome: PED
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "PED"
          significado: "Tráfego Pedestre"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PED"
          descrição: "Tráfego Pedestre"

    - Indivíduo:
        nome: PEN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "PEN"
          significado: "Pendente"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PEN"
          descrição: "Pendente"

    - Indivíduo:
        nome: PIV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "PIV"
          significado: "Pivotante"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PIV"
          descrição: "Pivotante"

    - Indivíduo:
        nome: PLF
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "PLF"
          significado: "Tipo Plafon"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PLF"
          descrição: "Tipo Plafon"

    - Indivíduo:
        nome: PNE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "PNE"
          significado: "Pessoa Necessidade Especial"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PNE"
          descrição: "Pessoa Necessidade Especial"

    - Indivíduo:
        nome: SCC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "SCC"
          significado: "Seccional"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SCC"
          descrição: "Seccional"

    - Indivíduo:
        nome: SEC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "SEC"
          significado: "Seca"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SEC"
          descrição: "Seca"

    - Indivíduo:
        nome: SEG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "SEG"
          significado: "Segurança"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SEG"
          descrição: "Segurança"

    - Indivíduo:
        nome: SOL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "SOL"
          significado: "Solar"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SOL"
          descrição: "Solar"

    - Indivíduo:
        nome: SPO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "SPO"
          significado: "Sobrepor"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SPO"
          descrição: "Sobrepor"

    - Indivíduo:
        nome: SUS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "SUS"
          significado: "Suspenso"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SUS"
          descrição: "Suspenso"

    - Indivíduo:
        nome: VEN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "VEN"
          significado: "Ventilado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "VEN"
          descrição: "Ventilado"

    - Indivíduo:
        nome: VEV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "VEV"
          significado: "Vaivem"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "VEV"
          descrição: "Vaivem"

    - Indivíduo:
        nome: VIV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "VIV"
          significado: "Visor e Ventilado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "VIV"
          descrição: "Visor e Ventilado"

    - Indivíduo:
        nome: VSO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica funcional ou de uso"
          sigla: "VSO"
          significado: "Visor"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "VSO"
          descrição: "Visor"

    - Indivíduo:
        nome: ALT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "ALT"
          significado: "Alta"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ALT"
          descrição: "Alta"

    - Indivíduo:
        nome: BXA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "BXA"
          significado: "Baixa"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "BXA"
          descrição: "Baixa"

    - Indivíduo:
        nome: EXT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "EXT"
          significado: "Exterior"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "EXT"
          descrição: "Exterior"

    - Indivíduo:
        nome: FRO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "FRO"
          significado: "Frontal"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "FRO"
          descrição: "Frontal"

    - Indivíduo:
        nome: HOR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "HOR"
          significado: "Horizontal"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "HOR"
          descrição: "Horizontal"

    - Indivíduo:
        nome: IEX
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "IEX"
          significado: "Interior-Exterior"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "IEX"
          descrição: "Interior-Exterior"

    - Indivíduo:
        nome: IFR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "IFR"
          significado: "Inferior"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "IFR"
          descrição: "Inferior"

    - Indivíduo:
        nome: ILH
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "ILH"
          significado: "Ilha "
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "ILH"
          descrição: "Ilha "

    - Indivíduo:
        nome: INT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "INT"
          significado: "Interior"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "INT"
          descrição: "Interior"

    - Indivíduo:
        nome: LAT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "LAT"
          significado: "Lateral"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "LAT"
          descrição: "Lateral"

    - Indivíduo:
        nome: LYO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "LYO"
          significado: "Layout"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "LYO"
          descrição: "Layout"

    - Indivíduo:
        nome: MOD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "MOD"
          significado: "Modulado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "MOD"
          descrição: "Modulado"

    - Indivíduo:
        nome: NOR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "NOR"
          significado: "Normal"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "NOR"
          descrição: "Normal"

    - Indivíduo:
        nome: PAD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "PAD"
          significado: "Padronizado"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PAD"
          descrição: "Padronizado"

    - Indivíduo:
        nome: PON
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "PON"
          significado: "Ponta "
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PON"
          descrição: "Ponta "

    - Indivíduo:
        nome: PRO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "PRO"
          significado: "Projeção"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "PRO"
          descrição: "Projeção"

    - Indivíduo:
        nome: REF
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "REF"
          significado: "Referência"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "REF"
          descrição: "Referência"

    - Indivíduo:
        nome: SIR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "SIR"
          significado: "Simetria"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SIR"
          descrição: "Simetria"

    - Indivíduo:
        nome: SUP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de posicionamento"
          sigla: "SUP"
          significado: "Superior"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "SUP"
          descrição: "Superior"

    - Indivíduo:
        nome: ALU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "ALU"
          significado: "Metálica de Alumínio"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Metálica de Alumínio"

    - Indivíduo:
        nome: ARD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "ARD"
          significado: "Ardósia"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Ardósia"

    - Indivíduo:
        nome: AZU
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "AZU"
          significado: "Azulejo"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Azulejo"

    - Indivíduo:
        nome: CEL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "CEL"
          significado: "Porcelanato"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Porcelanato"

    - Indivíduo:
        nome: CER
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "CER"
          significado: "Cerâmico"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Cerâmico"

    - Indivíduo:
        nome: CIM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "CIM"
          significado: "Cimentado"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Cimentado"

    - Indivíduo:
        nome: CON
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "CON"
          significado: "Concreto"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Concreto"

    - Indivíduo:
        nome: EUC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "EUC"
          significado: "Eucatex Ou Painel Naval"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Eucatex Ou Painel Naval"

    - Indivíduo:
        nome: GES
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "GES"
          significado: "Gesso"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Gesso"

    - Indivíduo:
        nome: GLT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "GLT"
          significado: "Pedra Granilite"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pedra Granilite"

    - Indivíduo:
        nome: GRA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "GRA"
          significado: "Pedra Granito"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pedra Granito"

    - Indivíduo:
        nome: LAM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "LAM"
          significado: "Laminado"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Laminado"

    - Indivíduo:
        nome: LHI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "LHI"
          significado: "Ladrilho Hidráulico"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Ladrilho Hidráulico"

    - Indivíduo:
        nome: MAD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "MAD"
          significado: "Madeira"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Madeira"

    - Indivíduo:
        nome: PMA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "PMA"
          significado: "Pedra Marmore"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pedra Marmore"

    - Indivíduo:
        nome: MET
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "MET"
          significado: "Metálico"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Metálico"

    - Indivíduo:
        nome: PAS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "PAS"
          significado: "Pastilhas"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pastilhas"

    - Indivíduo:
        nome: PDR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "PDR"
          significado: "Pedra"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pedra"

    - Indivíduo:
        nome: PIN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "PIN"
          significado: "Pintura"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pintura"

    - Indivíduo:
        nome: PQT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "PQT"
          significado: "Parquet"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Parquet"

    - Indivíduo:
        nome: SIL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "SIL"
          significado: "Pedra Artificial Silestone"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Pedra Artificial Silestone"

    - Indivíduo:
        nome: TAB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "TAB"
          significado: "Tábuas"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Tábuas"

    - Indivíduo:
        nome: TAC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "TAC"
          significado: "Tacos"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Tacos"

    - Indivíduo:
        nome: TCO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "TCO"
          significado: "Terra Compactada"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Terra Compactada"

    - Indivíduo:
        nome: VER
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "VER"
          significado: "Verde de Gramado"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Verde de Gramado"

    - Indivíduo:
        nome: VID
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "VID"
          significado: "Vidro"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Vidro"

    - Indivíduo:
        nome: VIN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Característica de materialidade"
          sigla: "VIN"
          significado: "Vinílico"
          categoria.revit: "OST_Materials , OST_PipeMaterials"
          classe.ifc: "IfcMaterial"
          código.abnt: "-"
          descrição: "Vinílico"

    - Indivíduo:
        nome: ACD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "ACD"
          significado: "Acesso Aos Departamentos"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Acesso Aos Departamentos"

    - Indivíduo:
        nome: ACE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "ACE"
          significado: "Antecâmara de Entrada "
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Antecâmara de Entrada "

    - Indivíduo:
        nome: APC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "APC"
          significado: "Acesso Principal Ao Conjunto"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Acesso Principal Ao Conjunto"

    - Indivíduo:
        nome: APP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "APP"
          significado: "Acesso Principal"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Acesso Principal"

    - Indivíduo:
        nome: ACS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "ACS"
          significado: "Antecâmara de Saída"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Antecâmara de Saída"

    - Indivíduo:
        nome: ANT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "ANT"
          significado: "Antecamera"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Antecamera"

    - Indivíduo:
        nome: AUD
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "AUD"
          significado: "Auditório"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Auditório"

    - Indivíduo:
        nome: BIB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "BIB"
          significado: "Biblioteca"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Biblioteca"

    - Indivíduo:
        nome: CAB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "CAB"
          significado: "Cabine"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Cabine"

    - Indivíduo:
        nome: CCI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "CCI"
          significado: "Circulação"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Circulação"

    - Indivíduo:
        nome: COP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "COP"
          significado: "Copa"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Copa"

    - Indivíduo:
        nome: COZ
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "COZ"
          significado: "Cozinha"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Cozinha"

    - Indivíduo:
        nome: GAB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "GAB"
          significado: "Gabinete"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Gabinete"

    - Indivíduo:
        nome: GUA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "GUA"
          significado: "Guarita"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Guarita"

    - Indivíduo:
        nome: JAR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "JAR"
          significado: "Jardim"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Jardim"

    - Indivíduo:
        nome: LAB
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "LAB"
          significado: "Laboratório"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Laboratório"

    - Indivíduo:
        nome: LIG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "LIG"
          significado: "Laboratório de Informática de Graduação"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Laboratório de Informática de Graduação"

    - Indivíduo:
        nome: NUC
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "NUC"
          significado: "Núcleo Elevador"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Núcleo Elevador"

    - Indivíduo:
        nome: POV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "POV"
          significado: "Poço Ventilação"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Poço Ventilação"

    - Indivíduo:
        nome: RES
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "RES"
          significado: "Restaurante"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Restaurante"

    - Indivíduo:
        nome: SEN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SEN"
          significado: "Sala de Ensáios"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Ensáios"

    - Indivíduo:
        nome: SER
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SER"
          significado: "Sala de Recepção"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Recepção"

    - Indivíduo:
        nome: SES
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SES"
          significado: "Sala de Espera"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Espera"

    - Indivíduo:
        nome: SHA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SHA"
          significado: "Shaft"
          categoria.revit: "OST_ShaftOpening"
          classe.ifc: "IfcOpeningElementOPENING"
          código.abnt: "-"
          descrição: "Shaft"

    - Indivíduo:
        nome: SLA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SLA"
          significado: "Sala de Aulas"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Aulas"

    - Indivíduo:
        nome: SPE
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SPE"
          significado: "Sala de Pesquisa"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Pesquisa"

    - Indivíduo:
        nome: STR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "STR"
          significado: "Sala de Trabalho"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Trabalho"

    - Indivíduo:
        nome: SVI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tipos de compartimentos"
          sigla: "SVI"
          significado: "Sala de Vigilância"
          categoria.revit: "OST_Rooms"
          classe.ifc: "IfcSpace"
          código.abnt: "-"
          descrição: "Sala de Vigilância"

    - Indivíduo:
        nome: BIO
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "BIO"
          significado: "Biologia"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Biologia"
          descrição: "Biologia"

    - Indivíduo:
        nome: ENT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "ENT"
          significado: "Entomologia"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Entomologia"
          descrição: "Entomologia"

    - Indivíduo:
        nome: FIS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "FIS"
          significado: "Física"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Física"
          descrição: "Física"

    - Indivíduo:
        nome: INF
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "INF"
          significado: "Informática"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Informática"
          descrição: "Informática"

    - Indivíduo:
        nome: MAG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "MAG"
          significado: "Magnética"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Magnética"
          descrição: "Magnética"

    - Indivíduo:
        nome: MOL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "MOL"
          significado: "Biologia Molecular"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Biologia molecular"
          descrição: "Biologia molecular"

    - Indivíduo:
        nome: QUI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "QUI"
          significado: "Química"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Química"
          descrição: "Química"

    - Indivíduo:
        nome: QUP
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "QUP"
          significado: "Química Em Pó"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Química em pó"
          descrição: "Química em pó"

    - Indivíduo:
        nome: SET
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "SET"
          significado: "Setorial"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Setorial"
          descrição: "Setorial"

    - Indivíduo:
        nome: CEN
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Funcões acadêmicas"
          sigla: "CEN"
          significado: "Central"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro: "Central"
          descrição: "Central"

    - Indivíduo:
        nome: 1PA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "1PA"
          significado: "Com 1 Painel"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Com 1 Painel"

    - Indivíduo:
        nome: 2PA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "2PA"
          significado: "Com 2 Paineis"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Com 2 Paineis"

    - Indivíduo:
        nome: 3PA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "3PA"
          significado: "Com 3 Paineis"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Com 3 Paineis"

    - Indivíduo:
        nome: 4PA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "4PA"
          significado: "Com 4 Paineis"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Com 4 Paineis"

    - Indivíduo:
        nome: 5PA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "5PA"
          significado: "Com 5 Paineis"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Com 5 Paineis"

    - Indivíduo:
        nome: 6PA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "6PA"
          significado: "Com 6 Paineis"
          categoria.revit: "OST_Windows"
          classe.ifc: "IfcWindow"
          código.abnt: "-"
          descrição: "Com 6 Paineis"

    - Indivíduo:
        nome: 1PI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "1PI"
          significado: "Com 1 Pia"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          parâmetro.numérico: "1"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: 2PI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "2PI"
          significado: "Com 2 Pias"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          parâmetro.numérico: "2"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: 3PI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "3PI"
          significado: "Com 3 Pias"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          parâmetro.numérico: "3"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: 4PI
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição"
          sigla: "4PI"
          significado: "Com 4 Pias"
          categoria.revit: "OST_PlumbingFixtures , OST_PlumbingEquipment"
          classe.ifc: "IfcSanitaryTerminal"
          código.abnt: "-"
          parâmetro.numérico: "4"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: MO1
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição modular"
          sigla: "MO1"
          significado: "Usa Modular Igual A 1"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro.numérico: "1"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: MO2
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição modular"
          sigla: "MO2"
          significado: "Usa Modular Igual A 2"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro.numérico: "2"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: MO3
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição modular"
          sigla: "MO3"
          significado: "Usa Modular Igual A 3"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro.numérico: "3"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: MO4
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição modular"
          sigla: "MO4"
          significado: "Usa Modular Igual A 4"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro.numérico: "4"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: MO5
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição modular"
          sigla: "MO5"
          significado: "Usa Modular Igual A 5"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro.numérico: "5"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: MO6
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Características de composição modular"
          sigla: "MO6"
          significado: "Usa Modular Igual A 6"
          categoria.revit: "-"
          classe.ifc: "-"
          código.abnt: "-"
          parâmetro.numérico: "6"
          descrição: "Valor Módular"

    - Indivíduo:
        nome: CAR
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "CAR"
          significado: "Carimbo"
          categoria.revit: "OST_TitleBlocks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Carimbo"

    - Indivíduo:
        nome: CRT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "CRT"
          significado: "Símbolo de Corte"
          categoria.revit: "OST_Sections"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Símbolo de Corte"

    - Indivíduo:
        nome: DET
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "DET"
          significado: "Símbolo de Chamada de Detalhe"
          categoria.revit: "OST_Callouts"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Símbolo de Chamada de Detalhe"

    - Indivíduo:
        nome: FOL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "FOL"
          significado: "Folha"
          categoria.revit: "OST_Sheets"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Folha"

    - Indivíduo:
        nome: LEG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "LEG"
          significado: "Legenda"
          categoria.revit: "OST_TextNotes"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Legenda"

    - Indivíduo:
        nome: NRT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "NRT"
          significado: "Símbolo de Norte"
          categoria.revit: "OST_GenericAnnotation"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Símbolo de Norte"

    - Indivíduo:
        nome: PRA
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "PRA"
          significado: "Prancha"
          categoria.revit: "OST_Sheets"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Prancha"

    - Indivíduo:
        nome: REV
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "REV"
          significado: "Revisões de Carimbo"
          categoria.revit: "OST_Revisions"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Revisões de Carimbo"

    - Indivíduo:
        nome: SIM
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "SIM"
          significado: "Símbolo Geral"
          categoria.revit: "OST_GenericAnnotation"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Símbolo Geral"

    - Indivíduo:
        nome: TAG
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "TAG"
          significado: "Símbolo de Etiqueta (Tag)"
          categoria.revit: "OST_Tags"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Símbolo de Etiqueta (Tag)"

    - Indivíduo:
        nome: TBL
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "TBL"
          significado: "Tabelas de Quantitativos"
          categoria.revit: "OST_Schedules"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Tabelas de Quantitativos"

    - Indivíduo:
        nome: TXT
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "TXT"
          significado: "Elemento de Anotação Textual"
          categoria.revit: "OST_TextNotes"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Elemento de Anotação Textual"

    - Indivíduo:
        nome: VIS
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Elementos simbólicos e documentais"
          sigla: "VIS"
          significado: "Símbolo de Vista de Elevação"
          categoria.revit: "OST_Elev , OST_ElevationMarks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Símbolo de Vista de Elevação"

    - Indivíduo:
        nome: A0
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tamanhos de pranchas"
          sigla: "A0"
          significado: "Prancha de Desenho de Tamanho A0"
          categoria.revit: "OST_TitleBlocks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Prancha de Desenho de Tamanho A0"

    - Indivíduo:
        nome: A1
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tamanhos de pranchas"
          sigla: "A1"
          significado: "Prancha de Desenho de Tamanho A1"
          categoria.revit: "OST_TitleBlocks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Prancha de Desenho de Tamanho A1"

    - Indivíduo:
        nome: A2
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tamanhos de pranchas"
          sigla: "A2"
          significado: "Prancha de Desenho de Tamanho A2"
          categoria.revit: "OST_TitleBlocks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Prancha de Desenho de Tamanho A2"

    - Indivíduo:
        nome: A3
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tamanhos de pranchas"
          sigla: "A3"
          significado: "Folha de Desenho de Tamanho A3"
          categoria.revit: "OST_TitleBlocks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Folha de Desenho de Tamanho A3"

    - Indivíduo:
        nome: A4
        classe: Código.N3
        Fatos:
          é.pertencente.a: "UFRJ.CT"
          grupo: "Tamanhos de pranchas"
          sigla: "A4"
          significado: "Folha de Desenho de Tamanho A4"
          categoria.revit: "OST_TitleBlocks"
          classe.ifc: "IfcAnnotation"
          código.abnt: "-"
          descrição: "Folha de Desenho de Tamanho A4"

---
