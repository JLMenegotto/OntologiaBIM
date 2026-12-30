---
type: NBR15965_0P
título: Arquivo de consulta do tema NBR15965_0P
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:21:35
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:58:08"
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

    - Classe: NBR.P.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Acústicas"
        es: "Norma NBR 15965 - Propiedades acústicas"
        en: "NBR 15965 Standard - Acoustic Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.90 ]"

    - Classe: NBR.P.Ambiental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Ambientais"
        es: "Norma NBR 15965 - Propiedades Medioambientales"
        en: "NBR 15965 Standard - Environmental Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.99 ]"

    - Classe: NBR.P.Barométrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Barométricas"
        es: "Norma NBR 15965 - Propiedades barométricas"
        en: "NBR 15965 Standard - Barometric Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.97 ]"

    - Classe: NBR.P.Acabamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Acabamento"
        es: "Norma NBR 15965 - Propiedades de acabado"
        en: "NBR 15965 Standard - Finishing Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.20.24 ]"

    - Classe: NBR.P.Combustão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Combustão"
        es: "Norma NBR 15965 - Propiedades de combustión"
        en: "NBR 15965 Standard - Combustion Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.60 ]"

    - Classe: NBR.P.Consumo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Consumo"
        es: "Norma NBR 15965 - Propiedades de consumo"
        en: "NBR 15965 Standard - Consumer Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.30 ]"

    - Classe: NBR.P.Custo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Custos e Compras"
        es: "Norma NBR 15965 - Propiedades de costos"
        en: "NBR 15965 Standard - Cost Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.30.20.41 ]"

    - Classe: NBR.P.Desempenho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Desempenho"
        es: "Norma NBR 15965 - Propiedades de prestaciones"
        en: "NBR 15965 Standard - Performance Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.10 ]"

    - Classe: NBR.P.Durabilidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Durabilidade"
        es: "Norma NBR 15965 - Propiedades de durabilidad"
        en: "NBR 15965 Standard - Durability Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.50 ]"

    - Classe: NBR.P.Endereçamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Endereçamento"
        es: "Norma NBR 15965 - Propiedades de direccionamiento"
        en: "NBR 15965 Standard - Addressing Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10 ]"

    - Classe: NBR.P.Envoltória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Envoltória"
        es: "Norma NBR 15965 - Propiedades de envolvente"
        en: "NBR 15965 Standard - Envelope Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.70 ]"

    - Classe: NBR.P.Fornecimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Fornecimento"
        es: "Norma NBR 15965 - Propiedades de suministro"
        en: "NBR 15965 Standard - Supply Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.20 ]"

    - Classe: NBR.P.Instalação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Instalação"
        es: "Norma NBR 15965 - Propiedades de instalación"
        en: "NBR 15965 Standard - Installation Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.50 ]"

    - Classe: NBR.P.GeoLocalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Localização"
        es: "Norma NBR 15965 - Propiedades de ubicación"
        en: "NBR 15965 Standard - Location Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.20 ]"

    - Classe: NBR.P.Permeabilidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Permeabilidade"
        es: "Norma NBR 15965 - Propiedades de permeabilidad"
        en: "NBR 15965 Standard - Permeability Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.80 ]"

    - Classe: NBR.P.Resultado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Resultado da Construção"
        es: "Norma NBR 15965 - Propiedades de resultados de la construcción"
        en: "NBR 15965 Standard - Construction Results Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10.40 ]"

    - Classe: NBR.P.Sustentabilidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Sustentabilidade"
        es: "Norma NBR 15965 - Propiedades sostenibles"
        en: "NBR 15965 Standard - Sustainability Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.70 ]"

    - Classe: NBR.P.Tolerância
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Tolerâncias"
        es: "Norma NBR 15965 - Propiedades de tolerancias"
        en: "NBR 15965 Standard - Tolerance Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.20 ]"

    - Classe: NBR.P.Dimensional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Dimensionais"
        es: "Norma NBR 15965 - Propiedades dimensionales"
        en: "NBR 15965 Standard - Dimensional Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50 ]"

    - Classe: NBR.P.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Estruturais"
        es: "Norma NBR 15965 - Propiedades estructurales"
        en: "NBR 15965 Standard - Structural Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.92 ]"

    - Classe: NBR.P.Física
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Físicas"
        es: "Norma NBR 15965 - Propiedades físicas"
        en: "NBR 15965 Standard - Physical Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.10 ]"

    - Classe: NBR.P.Formal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Formais"
        es: "Norma NBR 15965 - Propiedades formales"
        en: "NBR 15965 Standard - Formal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.20 ]"

    - Classe: NBR.P.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Ocupação"
        es: "Norma NBR 15965 - Propiedades de ocupación"
        en: "NBR 15965 Standard - Occupancy Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.30 ]"

    - Classe: NBR.P.Gasosa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Gasosa"
        es: "Norma NBR 15965 - Propiedades gaseosas"
        en: "NBR 15965 Standard - Gaseous Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.93 ]"

    - Classe: NBR.P.Identificadora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de identificação"
        es: "Norma NBR 15965 - Propiedades de identificación"
        en: "NBR 15965 Standard - ID Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10.50 ]"

    - Classe: NBR.P.Líquida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Líquida"
        es: "Norma NBR 15965 - Propiedades líquidas"
        en: "NBR 15965 Standard - Liquid Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.94 ]"

    - Classe: NBR.P.Massa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades da Massa"
        es: "Norma NBR 15965 - Propiedades masa"
        en: "NBR 15965 Standard - Mass Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.95 ]"

    - Classe: NBR.P.Força
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Força"
        es: "Norma NBR 15965 - Propiedades fuerza"
        en: "NBR 15965 Standard - Force Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.96 ]"

    - Classe: NBR.P.Legal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Legais"
        es: "Norma NBR 15965 - Propiedades legales"
        en: "NBR 15965 Standard - Legal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.90 ]"

    - Classe: NBR.P.Magnética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Magnéticas"
        es: "Norma NBR 15965 - Propiedades magnéticas"
        en: "NBR 15965 Standard - Magnetic Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.98 ]"

    - Classe: NBR.P.Mecânica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Mecânicas"
        es: "Norma NBR 15965 - Propiedades mecánicas"
        en: "NBR 15965 Standard - Mechanical Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.40 ]"

    - Classe: NBR.P.Modular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Modulares"
        es: "Norma NBR 15965 - Propiedades modulares"
        en: "NBR 15965 Standard - Modular Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.50.08 , 0P.50.50.08 ]"

    - Classe: NBR.P.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais"
        es: "Norma NBR 15965 - Propiedades de la construcción"
        en: "NBR 15965 Standard - Building Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70 ]"

    - Classe: NBR.P.Predial.de.Automação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Automação"
        es: "Norma NBR 15965 - Automatización de Propiedades de Edificios"
        en: "NBR 15965 Standard - Building Automation Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.10 ]"

    - Classe: NBR.P.Predial.de.Climatização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Climatização"
        es: "Norma NBR 15965 - Propiedades para edificios de aire acondicionado"
        en: "NBR 15965 Standard - Building Properties for Air Conditioning"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.08 ]"

    - Classe: NBR.P.Predial.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Elétrica"
        es: "Norma NBR 15965 - Propiedades de la Electricidad en la Construcción"
        en: "NBR 15965 Standard - Building Properties of Electrical"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.20 ]"

    - Classe: NBR.P.Predial.de.Energia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Energia"
        es: "Norma NBR 15965 - Propiedades energéticas de la construcción"
        en: "NBR 15965 Standard - Building Energy Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.60 ]"

    - Classe: NBR.P.Predial.de.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Incêndio"
        es: "Norma NBR 15965 - Propiedades de Edificios contra Incendios"
        en: "NBR 15965 Standard - Building Fire Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.04 ]"

    - Classe: NBR.P.Predial.de.Luminotécnica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Luminotécnica"
        es: "Norma NBR 15965 - Propiedades de la iluminación en el edificio"
        en: "NBR 15965 Standard - Building Lighting Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.30 ]"

    - Classe: NBR.P.Predial.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Telecom"
        es: "Norma NBR 15965 - Propiedades de Edificios de Telecomunicaciones"
        en: "NBR 15965 Standard - Building Telecom Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.40 ]"

    - Classe: NBR.P.Predial.de.Tubulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Tubulação"
        es: "Norma NBR 15965 - Propiedades de construcción de tuberías"
        en: "NBR 15965 Standard - Building Piping Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.06 ]"

    - Classe: NBR.P.Predial.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Segurança"
        es: "Norma NBR 15965 - Propiedades de Seguridad"
        en: "NBR 15965 Standard - Building Safety Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.50 ]"

    - Classe: NBR.P.Química
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Químicas"
        es: "Norma NBR 15965 - Propiedades químicas"
        en: "NBR 15965 Standard - Chemical Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.80 ]"

    - Classe: NBR.P.Relacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Relacionais"
        es: "Norma NBR 15965 - Propiedades Relacionales"
        en: "NBR 15965 Standard - Relational Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.60 ]"

    - Classe: NBR.P.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Telecomunicações"
        es: "Norma NBR 15965 - Propiedades Telecomunicaciones"
        en: "NBR 15965 Standard - Telecom Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10.60 ]"

    - Classe: NBR.P.Temporal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Temporais"
        es: "Norma NBR 15965 - Propiedades de tiempo"
        en: "NBR 15965 Standard - Temporal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.30 ]"

    - Classe: NBR.P.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Térmicas"
        es: "Norma NBR 15965 - Propiedades térmicas"
        en: "NBR 15965 Standard - Thermal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.91 ]"

    - Classe: NBR.P.Volumétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Volumétricas"
        es: "Norma NBR 15965 - Propiedades volumétricas"
        en: "NBR 15965 Standard - Volumetric Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.50 ]"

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
        nome: 0P.Parte2
        classe: NBR.Parte
        Fatos:
          é.pertencente.a: "NBR15965"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Normas"
          subtema: "Parte 2 da NBR 15.965"
          descrição: "Parte 2 - Publicada em 2012"

    - Indivíduo:
        nome: 0P
        classe: NBR.0P
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Normas"
          subtema: "Propriedades"
          descrição: "Propriedades dos objetos - Derivada de Tabela 49 da Omniclass"

    - Indivíduo:
        nome: 0P.10
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Propriedades de identificação"

    - Indivíduo:
        nome: 0P.10.10.00
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Códigos de identificação das edificações"

    - Indivíduo:
        nome: 0P.10.10.00.00
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Nome da edificação"

    - Indivíduo:
        nome: 0P.10.10.01
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Código de identificação do local"

    - Indivíduo:
        nome: 0P.10.10.03
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Tipo de local"

    - Indivíduo:
        nome: 0P.10.10.05
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Código de identificação do marco"

    - Indivíduo:
        nome: 0P.10.10.07
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Grupo da edificação"

    - Indivíduo:
        nome: 0P.10.10.11
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Número da edificação"

    - Indivíduo:
        nome: 0P.10.10.13
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Endereço"

    - Indivíduo:
        nome: 0P.10.10.13.01
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Tipo de logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.02
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Nome do logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.03
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Número no logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.04
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Complemento no logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.05
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Código de Endereçamento Postal CEP"

    - Indivíduo:
        nome: 0P.10.20
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Identificações de ambientes"

    - Indivíduo:
        nome: 0P.10.20.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Número do pavimento"

    - Indivíduo:
        nome: 0P.10.20.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Nome designado do ambiente"

    - Indivíduo:
        nome: 0P.10.20.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Nome padrão do ambiente"

    - Indivíduo:
        nome: 0P.10.20.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Número designado do ambiente"

    - Indivíduo:
        nome: 0P.10.20.09
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Número do ambiente"

    - Indivíduo:
        nome: 0P.10.20.11
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Rota de fuga"

    - Indivíduo:
        nome: 0P.10.30
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Identificações de ocupação"

    - Indivíduo:
        nome: 0P.10.30.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Classe de ocupação"

    - Indivíduo:
        nome: 0P.10.30.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Grupo funcional dos ocupantes"

    - Indivíduo:
        nome: 0P.10.30.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Demografia dos ocupantes"

    - Indivíduo:
        nome: 0P.10.30.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Ocupantes animais"

    - Indivíduo:
        nome: 0P.10.40.00
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Identificações de resultados de serviço de construção"

    - Indivíduo:
        nome: 0P.10.40.01
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Categoria"

    - Indivíduo:
        nome: 0P.10.40.01.01
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Subcategoria"

    - Indivíduo:
        nome: 0P.10.40.03
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Versão"

    - Indivíduo:
        nome: 0P.10.40.05
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Atributo Material ID Ref (padrão gbXML)"

    - Indivíduo:
        nome: 0P.10.40.07
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Atributo Object ID (padrão gbXML)"

    - Indivíduo:
        nome: 0P.10.40.09
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Classe IFC (lndustry Foundation Classes - ISO/PAS16739)"

    - Indivíduo:
        nome: 0P.10.40.11
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "IFD (International Framework for Dictionaries - IS012006-3)"

    - Indivíduo:
        nome: 0P.10.40.13
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Tipo de etiqueta"

    - Indivíduo:
        nome: 0P.10.40.15
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "RFID (Radio Frequency ID)"

    - Indivíduo:
        nome: 0P.10.40.17
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Código de barras"

    - Indivíduo:
        nome: 0P.10.40.19
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Número de rastreamento"

    - Indivíduo:
        nome: 0P.10.40.21
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Fonte dos dados"

    - Indivíduo:
        nome: 0P.10.40.21.01
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Número da posição"

    - Indivíduo:
        nome: 0P.10.40.21.02
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Referência do detalhe"

    - Indivíduo:
        nome: 0P.10.40.21.03
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Revisão atual"

    - Indivíduo:
        nome: 0P.10.40.21.04
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Certificado por"

    - Indivíduo:
        nome: 0P.10.40.21.05
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Aprovado por"

    - Indivíduo:
        nome: 0P.10.40.21.06
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Projetado por"

    - Indivíduo:
        nome: 0P.10.40.21.07
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Verificado por"

    - Indivíduo:
        nome: 0P.10.40.21.08
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Desenhado por"

    - Indivíduo:
        nome: 0P.10.40.21.09
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Caminho do arquivo"

    - Indivíduo:
        nome: 0P.10.40.21.10
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Emitido para"

    - Indivíduo:
        nome: 0P.10.40.21.11
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Emitido por"

    - Indivíduo:
        nome: 0P.10.50
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Identificações do produto"

    - Indivíduo:
        nome: 0P.10.50.01
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Nome da marca"

    - Indivíduo:
        nome: 0P.10.50.03
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Nome do fabricante"

    - Indivíduo:
        nome: 0P.10.50.05
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Número SKU (stock keeping unit)"

    - Indivíduo:
        nome: 0P.10.50.07
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Número EAN (European Article Number)"

    - Indivíduo:
        nome: 0P.10.50.09
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Marca registrada"

    - Indivíduo:
        nome: 0P.10.50.11
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Código UPC (Universal Product Code)"

    - Indivíduo:
        nome: 0P.10.60
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Identificações de comunicação"

    - Indivíduo:
        nome: 0P.10.60.01
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "URL (Uniform Resource Locator)"

    - Indivíduo:
        nome: 0P.10.60.03
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Código do pais na Internet"

    - Indivíduo:
        nome: 0P.10.60.05
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Número de telefone"

    - Indivíduo:
        nome: 0P.10.60.07
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Número de fax"

    - Indivíduo:
        nome: 0P.10.60.09
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Endereço de email"

    - Indivíduo:
        nome: 0P.10.60.11
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Endereço IP"

    - Indivíduo:
        nome: 0P.20
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Propriedades de localização"

    - Indivíduo:
        nome: 0P.20.10
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Locação geográfica"

    - Indivíduo:
        nome: 0P.20.10.01
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Latitude"

    - Indivíduo:
        nome: 0P.20.10.02
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Longitude"

    - Indivíduo:
        nome: 0P.20.10.03
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Altitude"

    - Indivíduo:
        nome: 0P.20.10.05
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Posição GPS"

    - Indivíduo:
        nome: 0P.20.10.06
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "WGS84"

    - Indivíduo:
        nome: 0P.20.10.07
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Orientação na bússola"

    - Indivíduo:
        nome: 0P.20.20
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Divisão geopolítica"

    - Indivíduo:
        nome: 0P.20.20.01
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Pais"

    - Indivíduo:
        nome: 0P.20.20.02
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Região"

    - Indivíduo:
        nome: 0P.20.20.03
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Estado"

    - Indivíduo:
        nome: 0P.20.20.04
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Região metropolitana"

    - Indivíduo:
        nome: 0P.20.20.05
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Município"

    - Indivíduo:
        nome: 0P.20.20.06
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Divisão municipal"

    - Indivíduo:
        nome: 0P.20.20.07
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Autoridade com jurisdição"

    - Indivíduo:
        nome: 0P.20.20.08
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Distrito para zoneamento"

    - Indivíduo:
        nome: 0P.20.20.09
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Distrito para planejamento"

    - Indivíduo:
        nome: 0P.20.20.10
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Descrição legal"

    - Indivíduo:
        nome: 0P.20.20.11
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Lote / terreno"

    - Indivíduo:
        nome: 0P.20.30
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Localização de fabricantes e produtos"

    - Indivíduo:
        nome: 0P.20.30.01
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da fabricação"

    - Indivíduo:
        nome: 0P.20.30.02
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da montagem"

    - Indivíduo:
        nome: 0P.20.30.03
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da armazenagem"

    - Indivíduo:
        nome: 0P.20.30.04
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da colheita"

    - Indivíduo:
        nome: 0P.30
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Propriedades de tempo o custo"

    - Indivíduo:
        nome: 0P.30.10
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Propriedades de prazo e programação"

    - Indivíduo:
        nome: 0P.30.10.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Idade"

    - Indivíduo:
        nome: 0P.30.10.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Faixa de idade"

    - Indivíduo:
        nome: 0P.30.10.03
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Intervalo de tempo"

    - Indivíduo:
        nome: 0P.30.10.04
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Incremento de tempo"

    - Indivíduo:
        nome: 0P.30.10.05
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo decorrido"

    - Indivíduo:
        nome: 0P.30.10.06
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de vida"

    - Indivíduo:
        nome: 0P.30.10.07
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de vida estimado"

    - Indivíduo:
        nome: 0P.30.10.08
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da compra"

    - Indivíduo:
        nome: 0P.30.10.09
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da extração"

    - Indivíduo:
        nome: 0P.30.10.10
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da colheita"

    - Indivíduo:
        nome: 0P.30.10.11
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da fabricação"

    - Indivíduo:
        nome: 0P.30.10.12
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da atualização"

    - Indivíduo:
        nome: 0P.30.10.13
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Atributo DayType (padrao gbXML)"

    - Indivíduo:
        nome: 0P.30.10.14
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de aprovisionamento"

    - Indivíduo:
        nome: 0P.30.10.15
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de preparação"

    - Indivíduo:
        nome: 0P.30.10.16
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de execução"

    - Indivíduo:
        nome: 0P.30.10.17
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo do processo"

    - Indivíduo:
        nome: 0P.30.10.18
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de espera inativo"

    - Indivíduo:
        nome: 0P.30.10.19
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de ciclo"

    - Indivíduo:
        nome: 0P.30.10.20
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de fluxo"

    - Indivíduo:
        nome: 0P.30.10.21
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de envio"

    - Indivíduo:
        nome: 0P.30.10.22
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Horário do envio"

    - Indivíduo:
        nome: 0P.30.10.23
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Horário da entrega"

    - Indivíduo:
        nome: 0P.30.10.24
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da entrega"

    - Indivíduo:
        nome: 0P.30.10.25
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de início de instalação"

    - Indivíduo:
        nome: 0P.30.10.26
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data final de instalação"

    - Indivíduo:
        nome: 0P.30.10.26.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de pega"

    - Indivíduo:
        nome: 0P.30.10.26.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Prazo de consumo"

    - Indivíduo:
        nome: 0P.30.10.26.03
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Prazo de validade"

    - Indivíduo:
        nome: 0P.30.10.26.04
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de secagem ao toque"

    - Indivíduo:
        nome: 0P.30.10.26.05
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de recobrimento"

    - Indivíduo:
        nome: 0P.30.10.26.06
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de cura"

    - Indivíduo:
        nome: 0P.30.10.27
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de inspeção no local"

    - Indivíduo:
        nome: 0P.30.10.28
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de teste no local"

    - Indivíduo:
        nome: 0P.30.10.29
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data do aceite"

    - Indivíduo:
        nome: 0P.30.10.30
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data do comissionamento"

    - Indivíduo:
        nome: 0P.30.10.31
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Fase do projeto"

    - Indivíduo:
        nome: 0P.30.10.31.31.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Fase de criação"

    - Indivíduo:
        nome: 0P.30.10.31.31.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Fase de demolição"

    - Indivíduo:
        nome: 0P.30.10.32
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de resposta do serviço"

    - Indivíduo:
        nome: 0P.30.10.33
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de arrnazenamento"

    - Indivíduo:
        nome: 0P.30.10.34
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo máximo de armazenamento"

    - Indivíduo:
        nome: 0P.30.10.35
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Operações a manutenção"

    - Indivíduo:
        nome: 0P.30.10.35.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Cronograma de depreciação"

    - Indivíduo:
        nome: 0P.30.10.35.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Cronograma de manutenção"

    - Indivíduo:
        nome: 0P.30.10.36
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de descomissionamento"

    - Indivíduo:
        nome: 0P.30.10.37
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de demolição"

    - Indivíduo:
        nome: 0P.30.10.38
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de descarte"

    - Indivíduo:
        nome: 0P.30.10.39
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de reciclagem"

    - Indivíduo:
        nome: 0P.30.10.40
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de remoção"

    - Indivíduo:
        nome: 0P.30.20.41
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Propriedades de custo"

    - Indivíduo:
        nome: 0P.30.20.41.01
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Tipo de moeda"

    - Indivíduo:
        nome: 0P.30.20.41.02
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Preço unitario"

    - Indivíduo:
        nome: 0P.30.20.41.03
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de atacado"

    - Indivíduo:
        nome: 0P.30.20.41.04
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de varejo"

    - Indivíduo:
        nome: 0P.30.20.41.05
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Preço de venda sugerido pelo fabricante"

    - Indivíduo:
        nome: 0P.30.20.41.06
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Desconto de custo"

    - Indivíduo:
        nome: 0P.30.20.41.07
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de frete"

    - Indivíduo:
        nome: 0P.30.20.41.08
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de instalação"

    - Indivíduo:
        nome: 0P.30.20.41.09
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Condições de compra"

    - Indivíduo:
        nome: 0P.40
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Propriedades do fornecimento"

    - Indivíduo:
        nome: 0P.40.10
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Propriedades do fabricante"

    - Indivíduo:
        nome: 0P.40.10.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Limitações do fabricante"

    - Indivíduo:
        nome: 0P.40.10.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Identificação do fabricante"

    - Indivíduo:
        nome: 0P.40.10.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Experiência do fabricante"

    - Indivíduo:
        nome: 0P.40.10.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Taxa de produção do fabricante"

    - Indivíduo:
        nome: 0P.40.10.04.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível de gerenciamento"

    - Indivíduo:
        nome: 0P.40.10.04.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível dos operadores"

    - Indivíduo:
        nome: 0P.40.10.04.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível dos controladores"

    - Indivíduo:
        nome: 0P.40.10.04.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível de campo"

    - Indivíduo:
        nome: 0P.40.10.05
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nome do projetista"

    - Indivíduo:
        nome: 0P.40.10.06
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Método de fabricação"

    - Indivíduo:
        nome: 0P.40.10.07
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Certificação do fabricante"

    - Indivíduo:
        nome: 0P.40.20
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Propriedades do produto"

    - Indivíduo:
        nome: 0P.40.20.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nome do produto"

    - Indivíduo:
        nome: 0P.40.20.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Em estoque"

    - Indivíduo:
        nome: 0P.40.20.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Pré-montado"

    - Indivíduo:
        nome: 0P.40.20.05
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Certificação do produto"

    - Indivíduo:
        nome: 0P.40.20.06
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Embalagem"

    - Indivíduo:
        nome: 0P.40.20.07
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível de qualidade"

    - Indivíduo:
        nome: 0P.40.20.08
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Grau"

    - Indivíduo:
        nome: 0P.40.20.08.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Residencial"

    - Indivíduo:
        nome: 0P.40.20.08.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Comercial"

    - Indivíduo:
        nome: 0P.40.20.08.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Pesado"

    - Indivíduo:
        nome: 0P.40.20.08.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Extra pesado"

    - Indivíduo:
        nome: 0P.40.20.09
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Espécie"

    - Indivíduo:
        nome: 0P.40.20.10
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Construção do produto"

    - Indivíduo:
        nome: 0P.40.20.10.00
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Características do produto"

    - Indivíduo:
        nome: 0P.40.20.10.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Tipo de superfície"

    - Indivíduo:
        nome: 0P.40.20.10.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Tipo de substrato"

    - Indivíduo:
        nome: 0P.40.20.11
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Estilo"

    - Indivíduo:
        nome: 0P.40.20.12
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Padrão"

    - Indivíduo:
        nome: 0P.40.20.13
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Padrão de relevo"

    - Indivíduo:
        nome: 0P.40.20.13.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Altura do padrão de relevo"

    - Indivíduo:
        nome: 0P.40.20.13.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Escala do padrão de relevo"

    - Indivíduo:
        nome: 0P.40.20.14
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Perfurações"

    - Indivíduo:
        nome: 0P.40.20.15
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Capa do produto"

    - Indivíduo:
        nome: 0P.40.20.16
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Modificações do produto"

    - Indivíduo:
        nome: 0P.40.20.17
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Configurações de fábrica"

    - Indivíduo:
        nome: 0P.40.20.18
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Acesso para manutenção"

    - Indivíduo:
        nome: 0P.40.20.20
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Acessórios"

    - Indivíduo:
        nome: 0P.40.20.21
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Opções"

    - Indivíduo:
        nome: 0P.40.20.22
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor"

    - Indivíduo:
        nome: 0P.40.20.22.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor interna"

    - Indivíduo:
        nome: 0P.40.20.22.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor externa"

    - Indivíduo:
        nome: 0P.40.20.22.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Codificação de cores"

    - Indivíduo:
        nome: 0P.40.20.22.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Lote da tinta"

    - Indivíduo:
        nome: 0P.40.20.22.05
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor integral"

    - Indivíduo:
        nome: 0P.40.20.23
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Orientação"

    - Indivíduo:
        nome: 0P.40.20.24
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento"

    - Indivíduo:
        nome: 0P.40.20.24.01
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento aplicado"

    - Indivíduo:
        nome: 0P.40.20.24.02
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento integral"

    - Indivíduo:
        nome: 0P.40.20.24.03
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento da face"

    - Indivíduo:
        nome: 0P.40.20.24.04
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Material de acabamento em campo"

    - Indivíduo:
        nome: 0P.40.20.24.05
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Método de acabamento em campo"

    - Indivíduo:
        nome: 0P.40.20.24.06
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Textura"

    - Indivíduo:
        nome: 0P.40.20.24.07
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Arremate"

    - Indivíduo:
        nome: 0P.40.20.24.08
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento de teto"

    - Indivíduo:
        nome: 0P.40.20.24.09
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento de parede"

    - Indivíduo:
        nome: 0P.40.20.24.10
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento de piso"

    - Indivíduo:
        nome: 0P.40.20.24.11
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Brilho"

    - Indivíduo:
        nome: 0P.40.20.24.12
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Polimento"

    - Indivíduo:
        nome: 0P.40.20.24.13
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Patina"

    - Indivíduo:
        nome: 0P.40.20.25
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento"

    - Indivíduo:
        nome: 0P.40.20.25.01
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento anti-microbiano"

    - Indivíduo:
        nome: 0P.40.20.25.02
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento de pressão"

    - Indivíduo:
        nome: 0P.40.20.25.03
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento fogo-retardante"

    - Indivíduo:
        nome: 0P.40.20.25.04
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento com herbicida"

    - Indivíduo:
        nome: 0P.40.20.25.05
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento com pesticida"

    - Indivíduo:
        nome: 0P.40.20.25.06
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento anti-corrosivo"

    - Indivíduo:
        nome: 0P.40.30
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Propriedades da garantia"

    - Indivíduo:
        nome: 0P.40.30.01
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Tipo de garantia do fabricante"

    - Indivíduo:
        nome: 0P.40.30.02
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Termos de garantia do fabricante"

    - Indivíduo:
        nome: 0P.40.30.03
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Tipo de garantia dos instaladores"

    - Indivíduo:
        nome: 0P.40.30.04
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Termos de garantia dos instaladores"

    - Indivíduo:
        nome: 0P.40.30.05
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Localização do serviço de garantia"

    - Indivíduo:
        nome: 0P.40.30.06
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Período de garantia"

    - Indivíduo:
        nome: 0P.40.30.06.01
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Data de início da garantia"

    - Indivíduo:
        nome: 0P.40.30.06.02
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Data de término da garantia"

    - Indivíduo:
        nome: 0P.40.40
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Propriedades do transporte"

    - Indivíduo:
        nome: 0P.40.40.01
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Método de transporte"

    - Indivíduo:
        nome: 0P.40.40.02
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Tipo de transportador"

    - Indivíduo:
        nome: 0P.40.40.03
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Embalagem para transporte"

    - Indivíduo:
        nome: 0P.40.40.04
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Protocolo de entrega"

    - Indivíduo:
        nome: 0P.40.40.05
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Termos de entrega"

    - Indivíduo:
        nome: 0P.40.50
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Propriedades de instalação"

    - Indivíduo:
        nome: 0P.40.50.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Configuração de instalação"

    - Indivíduo:
        nome: 0P.40.50.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Preparação da superfície"

    - Indivíduo:
        nome: 0P.40.50.03
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de instalação"

    - Indivíduo:
        nome: 0P.40.50.03.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método mecânico de conexão"

    - Indivíduo:
        nome: 0P.40.50.03.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por aderência"

    - Indivíduo:
        nome: 0P.40.50.03.03
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por sobreposição"

    - Indivíduo:
        nome: 0P.40.50.03.04
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por lastro"

    - Indivíduo:
        nome: 0P.40.50.03.05
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por adesivo"

    - Indivíduo:
        nome: 0P.40.50.04
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de fixação"

    - Indivíduo:
        nome: 0P.40.50.05
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Tipo de fixador"

    - Indivíduo:
        nome: 0P.40.50.06
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Propriedades do instalador"

    - Indivíduo:
        nome: 0P.40.50.06.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Experiência do instalador"

    - Indivíduo:
        nome: 0P.40.50.06.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Qualificação do instalador"

    - Indivíduo:
        nome: 0P.40.50.07
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Taxa de aplicação"

    - Indivíduo:
        nome: 0P.40.50.07.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Taxa de aplicação teórica"

    - Indivíduo:
        nome: 0P.40.50.07.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Taxa de aplicação real"

    - Indivíduo:
        nome: 0P.40.50.08
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Cobertura"

    - Indivíduo:
        nome: 0P.40.50.08.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Cobertura teórica"

    - Indivíduo:
        nome: 0P.40.50.08.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Cobertura real"

    - Indivíduo:
        nome: 0P.40.50.09
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de cotagem"

    - Indivíduo:
        nome: 0P.40.50.10
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de união"

    - Indivíduo:
        nome: 0P.40.50.10.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Tipo Junta / conexão"

    - Indivíduo:
        nome: 0P.40.50.10.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Tipo costura"

    - Indivíduo:
        nome: 0P.40.50.11
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Temperatura ambiente durante a instalação"

    - Indivíduo:
        nome: 0P.40.50.12
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de limpeza"

    - Indivíduo:
        nome: 0P.50
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Propriedades físicas"

    - Indivíduo:
        nome: 0P.50.10
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Propriedades de quantidade"

    - Indivíduo:
        nome: 0P.50.10.01
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Unidade de medida"

    - Indivíduo:
        nome: 0P.50.10.01.01
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Métrica"

    - Indivíduo:
        nome: 0P.50.10.01.02
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Imperial"

    - Indivíduo:
        nome: 0P.50.10.01.03
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Único"

    - Indivíduo:
        nome: 0P.50.10.01.04
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Conjunto"

    - Indivíduo:
        nome: 0P.50.10.01.05
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Par"

    - Indivíduo:
        nome: 0P.50.10.01.06
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Número"

    - Indivíduo:
        nome: 0P.50.10.01.07
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Quantidade de substáncia"

    - Indivíduo:
        nome: 0P.50.10.01.08
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Concentração"

    - Indivíduo:
        nome: 0P.50.10.01.09
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Distribução"

    - Indivíduo:
        nome: 0P.50.10.01.10
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Capacidade"

    - Indivíduo:
        nome: 0P.50.10.01.11
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Rendimento"

    - Indivíduo:
        nome: 0P.50.10.01.12
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Tamanho médio"

    - Indivíduo:
        nome: 0P.50.10.01.13
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Tamanho do Iote"

    - Indivíduo:
        nome: 0P.50.10.01.14
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Requisitos de espaço livre"

    - Indivíduo:
        nome: 0P.50.20
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Propriedades de forma"

    - Indivíduo:
        nome: 0P.50.20.01
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Forma"

    - Indivíduo:
        nome: 0P.50.20.02
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Contomo"

    - Indivíduo:
        nome: 0P.50.20.03
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Geometria"

    - Indivíduo:
        nome: 0P.50.20.04
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Modular"

    - Indivíduo:
        nome: 0P.50.20.05
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Lado - esquerdo ou direito"

    - Indivíduo:
        nome: 0P.50.20.06
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Perfil"

    - Indivíduo:
        nome: 0P.50.20.07
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Face"

    - Indivíduo:
        nome: 0P.50.20.08
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Aresta"

    - Indivíduo:
        nome: 0P.50.20.09
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Borda"

    - Indivíduo:
        nome: 0P.50.20.10
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Vértice"

    - Indivíduo:
        nome: 0P.50.20.11
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Ponto"

    - Indivíduo:
        nome: 0P.50.30
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensões simples"

    - Indivíduo:
        nome: 0P.50.30.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Tamanho padrão ou personalizado"

    - Indivíduo:
        nome: 0P.50.30.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Comprimento"

    - Indivíduo:
        nome: 0P.50.30.03
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Largura"

    - Indivíduo:
        nome: 0P.50.30.04
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Distância"

    - Indivíduo:
        nome: 0P.50.30.05
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Vão"

    - Indivíduo:
        nome: 0P.50.30.06
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Altura"

    - Indivíduo:
        nome: 0P.50.30.06.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Altura do peitoril"

    - Indivíduo:
        nome: 0P.50.30.06.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Altura de topo"

    - Indivíduo:
        nome: 0P.50.30.07
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Profundidade"

    - Indivíduo:
        nome: 0P.50.30.08
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura"

    - Indivíduo:
        nome: 0P.50.30.08.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura da cobertura"

    - Indivíduo:
        nome: 0P.50.30.08.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura do produto"

    - Indivíduo:
        nome: 0P.50.30.08.03
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura de filme seco"

    - Indivíduo:
        nome: 0P.50.30.09
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Bitola"

    - Indivíduo:
        nome: 0P.50.30.10
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Raio"

    - Indivíduo:
        nome: 0P.50.30.11
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espaçamento"

    - Indivíduo:
        nome: 0P.50.40
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensões de área"

    - Indivíduo:
        nome: 0P.50.40.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensões angulares"

    - Indivíduo:
        nome: 0P.50.40.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensão arbitrária"

    - Indivíduo:
        nome: 0P.50.40.03
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Area de locação líquida"

    - Indivíduo:
        nome: 0P.50.40.04
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Area de piso por ocupante"

    - Indivíduo:
        nome: 0P.50.40.05
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Area de piso equivalente"

    - Indivíduo:
        nome: 0P.50.40.06
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Diâmetro intemo"

    - Indivíduo:
        nome: 0P.50.40.07
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Diâmetro extemo"

    - Indivíduo:
        nome: 0P.50.40.08
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Circunferência"

    - Indivíduo:
        nome: 0P.50.40.09
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Perímetro"

    - Indivíduo:
        nome: 0P.50.40.10
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Ângulo no plano"

    - Indivíduo:
        nome: 0P.50.40.11
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Elevação"

    - Indivíduo:
        nome: 0P.50.40.12
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Caimento"

    - Indivíduo:
        nome: 0P.50.40.13
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Ângulo de inclinação"

    - Indivíduo:
        nome: 0P.50.40.14
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Ângulo sólido"

    - Indivíduo:
        nome: 0P.50.50
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volumes"

    - Indivíduo:
        nome: 0P.50.50.01
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume de líquido"

    - Indivíduo:
        nome: 0P.50.50.02
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume seco"

    - Indivíduo:
        nome: 0P.50.50.03
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume específico"

    - Indivíduo:
        nome: 0P.50.50.04
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume por unidade de tempo"

    - Indivíduo:
        nome: 0P.50.50.05
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume de infiltração de ar"

    - Indivíduo:
        nome: 0P.50.50.06
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume específico do ar"

    - Indivíduo:
        nome: 0P.50.50.07
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume de infiltração de agua"

    - Indivíduo:
        nome: 0P.50.50.08
        classe: NBR.P.Modular
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Módulos"
          descrição: "Módulo de seção"

    - Indivíduo:
        nome: 0P.50.50.09
        classe: NBR.P.Modular
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Módulos"
          descrição: "Momento de inércia de área"

    - Indivíduo:
        nome: 0P.50.60
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Medidas relacionais"

    - Indivíduo:
        nome: 0P.50.60.01
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Aceleração"

    - Indivíduo:
        nome: 0P.50.60.02
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Aceleração angular"

    - Indivíduo:
        nome: 0P.50.60.03
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Razão de aspecto"

    - Indivíduo:
        nome: 0P.50.60.04
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Variável dependente"

    - Indivíduo:
        nome: 0P.50.60.05
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Valor dependente"

    - Indivíduo:
        nome: 0P.50.60.06
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Frequência"

    - Indivíduo:
        nome: 0P.50.60.07
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "ldade relativa"

    - Indivíduo:
        nome: 0P.50.60.08
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Umidade relativa"

    - Indivíduo:
        nome: 0P.50.60.09
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Potência relativa"

    - Indivíduo:
        nome: 0P.50.60.10
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Variação relativa"

    - Indivíduo:
        nome: 0P.50.60.11
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Som relativo"

    - Indivíduo:
        nome: 0P.50.60.12
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Tempo relativo"

    - Indivíduo:
        nome: 0P.50.60.13
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Frequência rotacional"

    - Indivíduo:
        nome: 0P.50.60.14
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Velocidade"

    - Indivíduo:
        nome: 0P.50.60.15
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Unidade de análise"

    - Indivíduo:
        nome: 0P.50.60.16
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Vetor de velocidade"

    - Indivíduo:
        nome: 0P.50.60.16.01
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Velocidade angular"

    - Indivíduo:
        nome: 0P.50.60.16.02
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Velocidade relativa"

    - Indivíduo:
        nome: 0P.50.70
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Propriedades de sustentabilidade"

    - Indivíduo:
        nome: 0P.50.70.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização de materials e da edificação"

    - Indivíduo:
        nome: 0P.50.70.01.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais recuperados"

    - Indivíduo:
        nome: 0P.50.70.01.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais renovados"

    - Indivíduo:
        nome: 0P.50.70.01.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais reutilizados"

    - Indivíduo:
        nome: 0P.50.70.01.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização de paredes existentes"

    - Indivíduo:
        nome: 0P.50.70.01.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização pavimentos existentes"

    - Indivíduo:
        nome: 0P.50.70.01.06
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização de telhado existente"

    - Indivíduo:
        nome: 0P.50.70.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Método de colheita"

    - Indivíduo:
        nome: 0P.50.70.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Método de extração"

    - Indivíduo:
        nome: 0P.50.70.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclados"

    - Indivíduo:
        nome: 0P.50.70.04.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado por massa"

    - Indivíduo:
        nome: 0P.50.70.04.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado pós-industrial"

    - Indivíduo:
        nome: 0P.50.70.04.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado pré-consumo"

    - Indivíduo:
        nome: 0P.50.70.04.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado pós-consumo"

    - Indivíduo:
        nome: 0P.50.70.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais rapidamente renovaveis"

    - Indivíduo:
        nome: 0P.50.70.06
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais não-renováveis"

    - Indivíduo:
        nome: 0P.50.70.07
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Certificação de produtos sustentáveis"

    - Indivíduo:
        nome: 0P.50.70.08
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Certificação de fabricação sustentável"

    - Indivíduo:
        nome: 0P.50.70.08.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Índice de consumo de água"

    - Indivíduo:
        nome: 0P.50.70.08.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Emissões de COV (compostos orgânicos voláteis)"

    - Indivíduo:
        nome: 0P.50.70.08.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Resíduos reciclados"

    - Indivíduo:
        nome: 0P.50.70.08.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Resíduos líquidos"

    - Indivíduo:
        nome: 0P.50.70.08.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Poluição do ar"

    - Indivíduo:
        nome: 0P.50.70.08.06
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Emissões tóxicas"

    - Indivíduo:
        nome: 0P.50.70.08.07
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Poluição particulada"

    - Indivíduo:
        nome: 0P.50.70.09
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Analise do ciclo de vida (ACV)"

    - Indivíduo:
        nome: 0P.50.70.09.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Inventário do ciclo de vida"

    - Indivíduo:
        nome: 0P.50.70.09.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Análise do custo do ciclo de vida"

    - Indivíduo:
        nome: 0P.50.70.09.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Avaliação de impacto do ciclo de vida (AICV)"

    - Indivíduo:
        nome: 0P.50.70.09.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Impacto ambiental"

    - Indivíduo:
        nome: 0P.50.70.09.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Emissões de gases de efeito estufa"

    - Indivíduo:
        nome: 0P.50.70.10
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Declaração ambiental do produto"

    - Indivíduo:
        nome: 0P.50.70.11
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Pegada ecológica da cadeia de suprimentos"

    - Indivíduo:
        nome: 0P.50.70.12
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Manejo ambiental"

    - Indivíduo:
        nome: 0P.50.70.13
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Relocabilidade"

    - Indivíduo:
        nome: 0P.50.80
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Propriedades da composição química"

    - Indivíduo:
        nome: 0P.50.80.01
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Liga - Témpera"

    - Indivíduo:
        nome: 0P.50.80.02
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Biodegradabilidade"

    - Indivíduo:
        nome: 0P.50.80.03
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Envelhecimento quimico"

    - Indivíduo:
        nome: 0P.50.80.03.01
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Taxa de corrossão"

    - Indivíduo:
        nome: 0P.50.80.03.02
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Energia de ativação"

    - Indivíduo:
        nome: 0P.50.80.03.03
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Taxa de hidratação"

    - Indivíduo:
        nome: 0P.50.80.03.04
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Taxa de difusão"

    - Indivíduo:
        nome: 0P.50.80.04
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Composição química"

    - Indivíduo:
        nome: 0P.50.80.05
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Compatibilidade"

    - Indivíduo:
        nome: 0P.50.80.06
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Materiais constituintes"

    - Indivíduo:
        nome: 0P.50.80.07
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Maleabilidade"

    - Indivíduo:
        nome: 0P.50.80.08
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Solubilidade"

    - Indivíduo:
        nome: 0P.50.80.09
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Expansão"

    - Indivíduo:
        nome: 0P.50.80.10
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Encolhimento"

    - Indivíduo:
        nome: 0P.50.80.11
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Constante dielétrica"

    - Indivíduo:
        nome: 0P.50.80.12
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Constante galvânica"

    - Indivíduo:
        nome: 0P.50.80.13
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Matéria-prima"

    - Indivíduo:
        nome: 0P.50.80.14
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Odor"

    - Indivíduo:
        nome: 0P.50.90
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Propriedades de conteúdo regulamentado"

    - Indivíduo:
        nome: 0P.50.90.01
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Teor de COV"

    - Indivíduo:
        nome: 0P.50.90.02
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conformidade de COV"

    - Indivíduo:
        nome: 0P.50.90.03
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo de amianto"

    - Indivíduo:
        nome: 0P.50.90.04
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo de formaldeido"

    - Indivíduo:
        nome: 0P.50.90.05
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo de chumbo"

    - Indivíduo:
        nome: 0P.50.90.06
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Resistêcia à radição"

    - Indivíduo:
        nome: 0P.50.90.07
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo agressivo ao ozônio"

    - Indivíduo:
        nome: 0P.50.90.08
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Poluentes persistentes - bioacumulativos e tôxicos"

    - Indivíduo:
        nome: 0P.50.90.09
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Emissões de clorofluorcarbono (CFC)"

    - Indivíduo:
        nome: 0P.50.90.10
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Emissões de hidroclorofluorocarbonos (HCFC)"

    - Indivíduo:
        nome: 0P.50.90.11
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdos tóxicos"

    - Indivíduo:
        nome: 0P.50.90.12
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Toxicidade ecológica"

    - Indivíduo:
        nome: 0P.50.91
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Propriedades de temperatura"

    - Indivíduo:
        nome: 0P.50.91.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura absoluta"

    - Indivíduo:
        nome: 0P.50.91.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura ambiente"

    - Indivíduo:
        nome: 0P.50.91.02.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura ambiente exterior"

    - Indivíduo:
        nome: 0P.50.91.02.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura ambiente para a instalação"

    - Indivíduo:
        nome: 0P.50.91.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de fragilidade"

    - Indivíduo:
        nome: 0P.50.91.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de projeto"

    - Indivíduo:
        nome: 0P.50.91.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Tipos de temperatura"

    - Indivíduo:
        nome: 0P.50.91.05.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de condensacão"

    - Indivíduo:
        nome: 0P.50.91.05.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de deflexão"

    - Indivíduo:
        nome: 0P.50.91.05.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura no solo"

    - Indivíduo:
        nome: 0P.50.91.05.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura média"

    - Indivíduo:
        nome: 0P.50.91.05.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de radiação"

    - Indivíduo:
        nome: 0P.50.91.05.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ar interno"

    - Indivíduo:
        nome: 0P.50.91.05.07
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ar extemo"

    - Indivíduo:
        nome: 0P.50.91.05.08
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de fomecimento do ar"

    - Indivíduo:
        nome: 0P.50.91.05.09
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura da superffcie"

    - Indivíduo:
        nome: 0P.50.91.05.10
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bulbo seco no verso"

    - Indivíduo:
        nome: 0P.50.91.05.11
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bubo seco no invemo"

    - Indivíduo:
        nome: 0P.50.91.05.12
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bulbo úmido"

    - Indivíduo:
        nome: 0P.50.91.05.13
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bulbo úmido no verão"

    - Indivíduo:
        nome: 0P.50.91.05.14
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Pontos de temperatura"

    - Indivíduo:
        nome: 0P.50.91.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura mínima"

    - Indivíduo:
        nome: 0P.50.91.06.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura máxima"

    - Indivíduo:
        nome: 0P.50.91.06.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ponto de ebulição"

    - Indivíduo:
        nome: 0P.50.91.06.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ponto de orvalho"

    - Indivíduo:
        nome: 0P.50.91.06.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ponto de ignição"

    - Indivíduo:
        nome: 0P.50.91.06.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperature do ponto de congelamento"

    - Indivíduo:
        nome: 0P.50.91.06.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperature do ponto de fusao"

    - Indivíduo:
        nome: 0P.50.91.06.07
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Valor alvo do resfriamento"

    - Indivíduo:
        nome: 0P.50.91.06.08
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Valor alvo do aquecimento"

    - Indivíduo:
        nome: 0P.50.91.07
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixas de temperatura"

    - Indivíduo:
        nome: 0P.50.91.07.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixa de temperatura aceitável"

    - Indivíduo:
        nome: 0P.50.91.07.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Fabta de temperatura do ciclo"

    - Indivíduo:
        nome: 0P.50.91.07.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixa de temperatura de serviço"

    - Indivíduo:
        nome: 0P.50.91.07.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixa de média diária"

    - Indivíduo:
        nome: 0P.50.91.07.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Delta T"

    - Indivíduo:
        nome: 0P.50.91.08
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperaturas das faces (estado)"

    - Indivíduo:
        nome: 0P.50.91.08.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de transição de fase"

    - Indivíduo:
        nome: 0P.50.91.08.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Pressão de transição de fase"

    - Indivíduo:
        nome: 0P.50.91.08.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de transição do vidro"

    - Indivíduo:
        nome: 0P.50.91.08.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de Curie"

    - Indivíduo:
        nome: 0P.50.91.08.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de Néel"

    - Indivíduo:
        nome: 0P.50.91.08.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do Ponto Triplo"

    - Indivíduo:
        nome: 0P.50.91.09
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Aumento de temperatura"

    - Indivíduo:
        nome: 0P.50.91.10
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Intervalo de temperatura"

    - Indivíduo:
        nome: 0P.50.91.11
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura diferencial"

    - Indivíduo:
        nome: 0P.50.91.12
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Indice de calor"

    - Indivíduo:
        nome: 0P.50.92
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Propriedades de carga estrutural"

    - Indivíduo:
        nome: 0P.50.92.01
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Cargas estáticas"

    - Indivíduo:
        nome: 0P.50.92.01.01
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Método de ensaio de dureza"

    - Indivíduo:
        nome: 0P.50.92.02
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Cargas dinâmicas"

    - Indivíduo:
        nome: 0P.50.92.02.01
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de projeto"

    - Indivíduo:
        nome: 0P.50.92.02.02
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de vento"

    - Indivíduo:
        nome: 0P.50.92.02.03
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de neve"

    - Indivíduo:
        nome: 0P.50.92.02.04
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga viva horizontal"

    - Indivíduo:
        nome: 0P.50.92.02.05
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de impacto"

    - Indivíduo:
        nome: 0P.50.92.02.06
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga sísmica"

    - Indivíduo:
        nome: 0P.50.92.02.07
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carregamento móvel"

    - Indivíduo:
        nome: 0P.50.93
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Propriedades do ar e de outros gases"

    - Indivíduo:
        nome: 0P.50.93.01
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Qualidade do ar interno"

    - Indivíduo:
        nome: 0P.50.93.02
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Transmissão de vapor"

    - Indivíduo:
        nome: 0P.50.93.03
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Poluentes critério (criteria air pollutants)"

    - Indivíduo:
        nome: 0P.50.93.04
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel de dióxido de carbono"

    - Indivíduo:
        nome: 0P.50.93.05
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel de metano"

    - Indivíduo:
        nome: 0P.50.93.06
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel óxido nitroso"

    - Indivíduo:
        nome: 0P.50.93.07
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel de smog"

    - Indivíduo:
        nome: 0P.50.93.08
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Visibilidade"

    - Indivíduo:
        nome: 0P.50.94
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Propriedades dos líquidos"

    - Indivíduo:
        nome: 0P.50.94.01
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Concentração Iíquida"

    - Indivíduo:
        nome: 0P.50.94.02
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Taxa de evaporação dos Iíquidos"

    - Indivíduo:
        nome: 0P.50.94.03
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "pH dos líquidos"

    - Indivíduo:
        nome: 0P.50.94.04
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Expansão higrométrica"

    - Indivíduo:
        nome: 0P.50.94.05
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Higroscopicidade"

    - Indivíduo:
        nome: 0P.50.94.06
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Viscosidade do fluido"

    - Indivíduo:
        nome: 0P.50.94.07
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Densidade do fluido"

    - Indivíduo:
        nome: 0P.50.95
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Propriedades de massa"

    - Indivíduo:
        nome: 0P.50.95.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa"

    - Indivíduo:
        nome: 0P.50.95.01.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa por unidade de comprimento"

    - Indivíduo:
        nome: 0P.50.95.01.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa por unidade de área"

    - Indivíduo:
        nome: 0P.50.95.01.03
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa por unidade de tempo"

    - Indivíduo:
        nome: 0P.50.95.01.04
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa molar"

    - Indivíduo:
        nome: 0P.50.95.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Peso"

    - Indivíduo:
        nome: 0P.50.95.02.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Classificação de peso"

    - Indivíduo:
        nome: 0P.50.95.02.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Peso do frete"

    - Indivíduo:
        nome: 0P.50.95.03
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade"

    - Indivíduo:
        nome: 0P.50.95.03.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade da massa"

    - Indivíduo:
        nome: 0P.50.95.03.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade da gravidade específica"

    - Indivíduo:
        nome: 0P.50.95.03.03
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade do momento angular"

    - Indivíduo:
        nome: 0P.50.95.03.04
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade do momento de inércia"

    - Indivíduo:
        nome: 0P.50.95.03.05
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade do momento"

    - Indivíduo:
        nome: 0P.50.95.04
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Gravidade especifica"

    - Indivíduo:
        nome: 0P.50.95.05
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Momento"

    - Indivíduo:
        nome: 0P.50.95.05.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Momento angular"

    - Indivíduo:
        nome: 0P.50.95.06
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Eficiência da troca"

    - Indivíduo:
        nome: 0P.50.95.07
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Teor de umidade inicial"

    - Indivíduo:
        nome: 0P.50.95.08
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Teor de umidade final"

    - Indivíduo:
        nome: 0P.50.96
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Propriedades de força"

    - Indivíduo:
        nome: 0P.50.96.01
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Força - propriedades gerais"

    - Indivíduo:
        nome: 0P.50.96.02
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Forças aplicadas"

    - Indivíduo:
        nome: 0P.50.96.03
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Força por unidade de comprimento"

    - Indivíduo:
        nome: 0P.50.96.04
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Tensão superficial"

    - Indivíduo:
        nome: 0P.50.96.05
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Impulso em relação à massa"

    - Indivíduo:
        nome: 0P.50.96.06
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Viscosidade"

    - Indivíduo:
        nome: 0P.50.96.06.01
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Viscosidade dinâmica"

    - Indivíduo:
        nome: 0P.50.96.06.02
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Viscosidade cinemática"

    - Indivíduo:
        nome: 0P.50.96.07
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Momento de força"

    - Indivíduo:
        nome: 0P.50.96.08
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Momento de Inércia"

    - Indivíduo:
        nome: 0P.50.96.09
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Torque"

    - Indivíduo:
        nome: 0P.50.96.10
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Força eletromotriz"

    - Indivíduo:
        nome: 0P.50.97
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Propriedades da pressão"

    - Indivíduo:
        nome: 0P.50.97.01
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão absoluta"

    - Indivíduo:
        nome: 0P.50.97.02
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão do ar"

    - Indivíduo:
        nome: 0P.50.97.02.01
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão estática de ar cíclica"

    - Indivíduo:
        nome: 0P.50.97.02.02
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão estática de ar uniforme"

    - Indivíduo:
        nome: 0P.50.97.03
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão ambiente"

    - Indivíduo:
        nome: 0P.50.97.04
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressões aplicadas"

    - Indivíduo:
        nome: 0P.50.97.05
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão atmosférica"

    - Indivíduo:
        nome: 0P.50.97.06
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão calibrada"

    - Indivíduo:
        nome: 0P.50.97.07
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão projetada"

    - Indivíduo:
        nome: 0P.50.97.08
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão do medidor"

    - Indivíduo:
        nome: 0P.50.97.09
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Vazamento sob pressão"

    - Indivíduo:
        nome: 0P.50.97.10
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão residual"

    - Indivíduo:
        nome: 0P.50.97.11
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão estática"

    - Indivíduo:
        nome: 0P.50.97.12
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Diferencial de pressão estática"

    - Indivíduo:
        nome: 0P.50.97.13
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Queda de pressão"

    - Indivíduo:
        nome: 0P.50.97.14
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão de vácuo"

    - Indivíduo:
        nome: 0P.50.97.15
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão de vapor"

    - Indivíduo:
        nome: 0P.50.97.16
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão de vento"

    - Indivíduo:
        nome: 0P.50.98
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Propriedades do magnetismo"

    - Indivíduo:
        nome: 0P.50.98.01
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Fluxo magnético"

    - Indivíduo:
        nome: 0P.50.98.02
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Potencial vetorial magnético"

    - Indivíduo:
        nome: 0P.50.98.03
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Permeância magnética"

    - Indivíduo:
        nome: 0P.50.98.04
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Indutáncia mútua"

    - Indivíduo:
        nome: 0P.50.98.05
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Diferença de potencial magnético"

    - Indivíduo:
        nome: 0P.50.98.06
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Força magnetomotriz"

    - Indivíduo:
        nome: 0P.50.98.07
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Indução magnética"

    - Indivíduo:
        nome: 0P.50.99
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Propriedades ambientais"

    - Indivíduo:
        nome: 0P.50.99.01
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Classificação sísmica"

    - Indivíduo:
        nome: 0P.50.99.02
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Critérios de projeto"

    - Indivíduo:
        nome: 0P.50.99.03
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Velocidade do vento"

    - Indivíduo:
        nome: 0P.50.99.04
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Classe climática"

    - Indivíduo:
        nome: 0P.50.99.05
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Concentração de ozônio"

    - Indivíduo:
        nome: 0P.50.99.06
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Características do terreno"

    - Indivíduo:
        nome: 0P.50.99.07
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Tipo de corpo d'água"

    - Indivíduo:
        nome: 0P.60
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Propriedades de desempenho"

    - Indivíduo:
        nome: 0P.60.10
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Propriedades de ensaio"

    - Indivíduo:
        nome: 0P.60.10.01
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de ensaio"

    - Indivíduo:
        nome: 0P.60.10.02
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Autoridade de ensaio"

    - Indivíduo:
        nome: 0P.60.10.03
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Condições de ensaio"

    - Indivíduo:
        nome: 0P.60.10.04
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Padrão de referência"

    - Indivíduo:
        nome: 0P.60.10.05
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Protocolo de inspeção"

    - Indivíduo:
        nome: 0P.60.10.06
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Ensaio de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.01
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de inspeção de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.02
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Data do ensaio de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.03
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de ensaio de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.04
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Nível de conformidade da fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.05
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Grau de referência da fábrica"

    - Indivíduo:
        nome: 0P.60.10.07
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Ensaio de campo"

    - Indivíduo:
        nome: 0P.60.10.07.01
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de inspeção de campo"

    - Indivíduo:
        nome: 0P.60.10.07.02
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de teste de campo"

    - Indivíduo:
        nome: 0P.60.10.07.03
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Nível de conformidade em campo"

    - Indivíduo:
        nome: 0P.60.10.07.04
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Grau de referência em campo"

    - Indivíduo:
        nome: 0P.60.20
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Propriedades de tolerância"

    - Indivíduo:
        nome: 0P.60.20.01
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância à deflexão"

    - Indivíduo:
        nome: 0P.60.20.02
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância dimensional"

    - Indivíduo:
        nome: 0P.60.20.02.01
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de planicidade"

    - Indivíduo:
        nome: 0P.60.20.02.02
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de comprimento"

    - Indivíduo:
        nome: 0P.60.20.02.03
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de espessura"

    - Indivíduo:
        nome: 0P.60.20.02.04
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância à deformação"

    - Indivíduo:
        nome: 0P.60.20.02.05
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de largura"

    - Indivíduo:
        nome: 0P.60.20.02.06
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Inclinação"

    - Indivíduo:
        nome: 0P.60.20.03
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância da forma"

    - Indivíduo:
        nome: 0P.60.20.04
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de instalação"

    - Indivíduo:
        nome: 0P.60.20.05
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Aprumamento"

    - Indivíduo:
        nome: 0P.60.20.06
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Esquadrejamento"

    - Indivíduo:
        nome: 0P.60.20.07
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Nivelamento"

    - Indivíduo:
        nome: 0P.60.20.08
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância da textura"

    - Indivíduo:
        nome: 0P.60.30
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Propriedades de função e de uso"

    - Indivíduo:
        nome: 0P.60.30.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Eficiência funcional"

    - Indivíduo:
        nome: 0P.60.30.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Limitações funcionais"

    - Indivíduo:
        nome: 0P.60.30.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Método de operação"

    - Indivíduo:
        nome: 0P.60.30.03.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Operação manual"

    - Indivíduo:
        nome: 0P.60.30.03.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Operação elétrica"

    - Indivíduo:
        nome: 0P.60.30.03.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Operação pneumática"

    - Indivíduo:
        nome: 0P.60.30.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade Funcional"

    - Indivíduo:
        nome: 0P.60.30.04.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Ocupação máxima"

    - Indivíduo:
        nome: 0P.60.30.04.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade operacional"

    - Indivíduo:
        nome: 0P.60.30.04.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade avaliada"

    - Indivíduo:
        nome: 0P.60.30.04.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade de interrupção"

    - Indivíduo:
        nome: 0P.60.30.04.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade cíclica"

    - Indivíduo:
        nome: 0P.60.30.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Desempenho em conformidade"

    - Indivíduo:
        nome: 0P.60.30.06
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Taxa de cobertura"

    - Indivíduo:
        nome: 0P.60.30.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de"

    - Indivíduo:
        nome: 0P.60.30.07.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de acrescentar em"

    - Indivíduo:
        nome: 0P.60.30.07.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de aplicação"

    - Indivíduo:
        nome: 0P.60.30.07.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de montagem"

    - Indivíduo:
        nome: 0P.60.30.07.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de instalação"

    - Indivíduo:
        nome: 0P.60.30.07.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de movimentação"

    - Indivíduo:
        nome: 0P.60.30.07.06
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de colocação"

    - Indivíduo:
        nome: 0P.60.30.07.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de relocação"

    - Indivíduo:
        nome: 0P.60.30.07.08
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de remoção"

    - Indivíduo:
        nome: 0P.60.30.07.09
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de armazenamento"

    - Indivíduo:
        nome: 0P.60.30.08
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Manutenabilidade"

    - Indivíduo:
        nome: 0P.60.30.09
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequação"

    - Indivíduo:
        nome: 0P.60.30.09.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para exposição externa"

    - Indivíduo:
        nome: 0P.60.30.09.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para imersão continua"

    - Indivíduo:
        nome: 0P.60.30.09.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para contato com o solo"

    - Indivíduo:
        nome: 0P.60.30.09.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para uso marítimo"

    - Indivíduo:
        nome: 0P.60.30.10
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Trabalhabilidade"

    - Indivíduo:
        nome: 0P.60.30.11
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Resistência às intempéries"

    - Indivíduo:
        nome: 0P.60.30.12
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Resíduos produzidos com o uso"

    - Indivíduo:
        nome: 0P.60.40
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Propriedades de resistência"

    - Indivíduo:
        nome: 0P.60.40.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de adesão"

    - Indivíduo:
        nome: 0P.60.40.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Flexibilidade"

    - Indivíduo:
        nome: 0P.60.40.03
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Momento de flexão"

    - Indivíduo:
        nome: 0P.60.40.04
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Raio de dobra"

    - Indivíduo:
        nome: 0P.60.40.05
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à dobra"

    - Indivíduo:
        nome: 0P.60.40.06
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de união"

    - Indivíduo:
        nome: 0P.60.40.07
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Compressibilidade"

    - Indivíduo:
        nome: 0P.60.40.08
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência compressiva"

    - Indivíduo:
        nome: 0P.60.40.09
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força compressiva"

    - Indivíduo:
        nome: 0P.60.40.10
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à deformação"

    - Indivíduo:
        nome: 0P.60.40.11
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Ductilidade"

    - Indivíduo:
        nome: 0P.60.40.12
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Elasticidade"

    - Indivíduo:
        nome: 0P.60.40.13
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Alongamento"

    - Indivíduo:
        nome: 0P.60.40.13.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Alongamento no escoamento"

    - Indivíduo:
        nome: 0P.60.40.13.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Alongamento final"

    - Indivíduo:
        nome: 0P.60.40.14
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao desprendimento"

    - Indivíduo:
        nome: 0P.60.40.15
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à fadiga"

    - Indivíduo:
        nome: 0P.60.40.16
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência da fibra"

    - Indivíduo:
        nome: 0P.60.40.17
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à flexão"

    - Indivíduo:
        nome: 0P.60.40.17.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à flexão - paralela"

    - Indivíduo:
        nome: 0P.60.40.17.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à flexão - perpendicular"

    - Indivíduo:
        nome: 0P.60.40.18
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Energia de fratura"

    - Indivíduo:
        nome: 0P.60.40.19
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à fratura"

    - Indivíduo:
        nome: 0P.60.40.20
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Fricção"

    - Indivíduo:
        nome: 0P.60.40.21
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Dureza"

    - Indivíduo:
        nome: 0P.60.40.22
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao impacto"

    - Indivíduo:
        nome: 0P.60.40.23
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao ataque intencional"

    - Indivíduo:
        nome: 0P.60.40.23.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência a roubo"

    - Indivíduo:
        nome: 0P.60.40.23.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência balística"

    - Indivíduo:
        nome: 0P.60.40.23.03
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao estouro"

    - Indivíduo:
        nome: 0P.60.40.23.04
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência a projétil"

    - Indivíduo:
        nome: 0P.60.40.24
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força do campo magnético"

    - Indivíduo:
        nome: 0P.60.40.25
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Módulo de elasticidade"

    - Indivíduo:
        nome: 0P.60.40.26
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à descarnação"

    - Indivíduo:
        nome: 0P.60.40.27
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Limite proporcional"

    - Indivíduo:
        nome: 0P.60.40.28
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à punção"

    - Indivíduo:
        nome: 0P.60.40.28.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à perfuração estática"

    - Indivíduo:
        nome: 0P.60.40.28.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à perfuração dinâmica"

    - Indivíduo:
        nome: 0P.60.40.29
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de lançamento"

    - Indivíduo:
        nome: 0P.60.40.30
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao cisalhamento"

    - Indivíduo:
        nome: 0P.60.40.31
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Rigidez"

    - Indivíduo:
        nome: 0P.60.40.32
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Tensão mecânica"

    - Indivíduo:
        nome: 0P.60.40.33
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Fadiga"

    - Indivíduo:
        nome: 0P.60.40.34
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Avaliação de fadiga"

    - Indivíduo:
        nome: 0P.60.40.35
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Tensão de superfície"

    - Indivíduo:
        nome: 0P.60.40.36
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao rasgo"

    - Indivíduo:
        nome: 0P.60.40.37
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de rasgo"

    - Indivíduo:
        nome: 0P.60.40.38
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de tração"

    - Indivíduo:
        nome: 0P.60.40.39
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força máxima"

    - Indivíduo:
        nome: 0P.60.40.40
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à carga do vento uniforme"

    - Indivíduo:
        nome: 0P.60.40.41
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "vibração"

    - Indivíduo:
        nome: 0P.60.40.42
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à pressão do vento ascendente"

    - Indivíduo:
        nome: 0P.60.40.43
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Tensão de escoamento"

    - Indivíduo:
        nome: 0P.60.50
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Propriedades de durabilidade"

    - Indivíduo:
        nome: 0P.60.50.01
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à abrasão"

    - Indivíduo:
        nome: 0P.60.50.02
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao mal uso"

    - Indivíduo:
        nome: 0P.60.50.03
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência aos ácidos"

    - Indivíduo:
        nome: 0P.60.50.04
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência aos álcoois"

    - Indivíduo:
        nome: 0P.60.50.05
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a animais"

    - Indivíduo:
        nome: 0P.60.50.06
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a bactérias"

    - Indivíduo:
        nome: 0P.60.50.07
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência química"

    - Indivíduo:
        nome: 0P.60.50.08
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à corrosão"

    - Indivíduo:
        nome: 0P.60.50.09
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à rachadura"

    - Indivíduo:
        nome: 0P.60.50.10
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao apodrecimento"

    - Indivíduo:
        nome: 0P.60.50.11
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à degradação"

    - Indivíduo:
        nome: 0P.60.50.12
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Taxa de delaminação"

    - Indivíduo:
        nome: 0P.60.50.13
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao desbotamento"

    - Indivíduo:
        nome: 0P.60.50.14
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à fadiga"

    - Indivíduo:
        nome: 0P.60.50.15
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Coeficiente de atrito"

    - Indivíduo:
        nome: 0P.60.50.16
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a fungos"

    - Indivíduo:
        nome: 0P.60.50.17
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à colisão"

    - Indivíduo:
        nome: 0P.60.50.18
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a entalhes"

    - Indivíduo:
        nome: 0P.60.50.19
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao infravermelho"

    - Indivíduo:
        nome: 0P.60.50.20
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência aos Insetos"

    - Indivíduo:
        nome: 0P.60.50.21
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Lubrificação"

    - Indivíduo:
        nome: 0P.60.50.22
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Durabilidade da manutenção"

    - Indivíduo:
        nome: 0P.60.50.23
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Durabilidade mecânica"

    - Indivíduo:
        nome: 0P.60.50.24
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a microorganismos"

    - Indivíduo:
        nome: 0P.60.50.25
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao mofo"

    - Indivíduo:
        nome: 0P.60.50.26
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao ozónio"

    - Indivíduo:
        nome: 0P.60.50.27
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao crescimento de plantas"

    - Indivíduo:
        nome: 0P.60.50.28
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a manchas"

    - Indivíduo:
        nome: 0P.60.50.29
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a cupim"

    - Indivíduo:
        nome: 0P.60.50.30
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao choque térmico"

    - Indivíduo:
        nome: 0P.60.50.31
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ultravioleta (UV)"

    - Indivíduo:
        nome: 0P.60.50.32
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Coeficiente de desgaste"

    - Indivíduo:
        nome: 0P.60.50.33
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Taxa de desgaste"

    - Indivíduo:
        nome: 0P.60.60
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Propriedades de combustão"

    - Indivíduo:
        nome: 0P.60.60.01
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fonte de calor artificial"

    - Indivíduo:
        nome: 0P.60.60.02
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Combustibilidade"

    - Indivíduo:
        nome: 0P.60.60.03
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Índice de resistência ao fogo"

    - Indivíduo:
        nome: 0P.60.60.04
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Severidade do fogo"

    - Indivíduo:
        nome: 0P.60.60.05
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fonte do fogo"

    - Indivíduo:
        nome: 0P.60.60.06
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Tipo de fogo"

    - Indivíduo:
        nome: 0P.60.60.07
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Propagação da chama"

    - Indivíduo:
        nome: 0P.60.60.08
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "índice de propagação da chama"

    - Indivíduo:
        nome: 0P.60.60.09
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Inflamabilidade"

    - Indivíduo:
        nome: 0P.60.60.10
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Ignitibilidade"

    - Indivíduo:
        nome: 0P.60.60.11
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Taxa de liberação de calor"

    - Indivíduo:
        nome: 0P.60.60.12
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Densidade da fumaça"

    - Indivíduo:
        nome: 0P.60.60.13
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Índice de emissão de fumaça"

    - Indivíduo:
        nome: 0P.60.60.14
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fumaça produzida"

    - Indivíduo:
        nome: 0P.60.60.15
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Características de queima da superfície"

    - Indivíduo:
        nome: 0P.60.60.16
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Resistência à explosão"

    - Indivíduo:
        nome: 0P.60.60.17
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Resistência ao fogo"

    - Indivíduo:
        nome: 0P.60.60.18
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Resistência à ignição"

    - Indivíduo:
        nome: 0P.60.60.19
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fluxo crítico radiante"

    - Indivíduo:
        nome: 0P.60.70
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Propriedades da envoltória"

    - Indivíduo:
        nome: 0P.60.70.01
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Absortância"

    - Indivíduo:
        nome: 0P.60.70.02
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Infiltração de ar"

    - Indivíduo:
        nome: 0P.60.70.03
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Estanqueidade ao ar"

    - Indivíduo:
        nome: 0P.60.70.04
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Vazamento de ar"

    - Indivíduo:
        nome: 0P.60.70.05
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Penetração da água"

    - Indivíduo:
        nome: 0P.60.70.06
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Fator de resistência de condensação"

    - Indivíduo:
        nome: 0P.60.70.07
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Valor R"

    - Indivíduo:
        nome: 0P.60.70.08
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Valor R no Sistema Internacional (RSI)"

    - Indivíduo:
        nome: 0P.60.70.09
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Valor U"

    - Indivíduo:
        nome: 0P.60.70.10
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "USI"

    - Indivíduo:
        nome: 0P.60.70.11
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Densidade de isolamento"

    - Indivíduo:
        nome: 0P.60.70.12
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Perfil de isolamento"

    - Indivíduo:
        nome: 0P.60.70.12.01
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Inclinado"

    - Indivíduo:
        nome: 0P.60.70.12.02
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Plano"

    - Indivíduo:
        nome: 0P.60.70.13
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Propriedades das aberturas"

    - Indivíduo:
        nome: 0P.60.70.13.01
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Tipo de abertura"

    - Indivíduo:
        nome: 0P.60.70.13.02
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Número da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.03
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Transmitância da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.04
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Reflectância da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.05
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Emitância da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.06
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Condutividade da abertura"

    - Indivíduo:
        nome: 0P.60.70.14
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de ganho de calor solar (SHGC)"

    - Indivíduo:
        nome: 0P.60.70.15
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de sombreamento"

    - Indivíduo:
        nome: 0P.60.70.16
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de transferência de calor"

    - Indivíduo:
        nome: 0P.60.70.17
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Calor específico"

    - Indivíduo:
        nome: 0P.60.70.18
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Energia térmica interna"

    - Indivíduo:
        nome: 0P.60.70.19
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de expansão térmica linear"

    - Indivíduo:
        nome: 0P.60.70.20
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Resistência térmica de longo prazo"

    - Indivíduo:
        nome: 0P.60.70.21
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Entrada de calor específico"

    - Indivíduo:
        nome: 0P.60.70.22
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Ruptura térmica"

    - Indivíduo:
        nome: 0P.60.70.23
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Condutância térmica"

    - Indivíduo:
        nome: 0P.60.70.24
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Condutividade térmica"

    - Indivíduo:
        nome: 0P.60.70.25
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Difusividade Térmica"

    - Indivíduo:
        nome: 0P.60.70.26
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Isolamento térmico"

    - Indivíduo:
        nome: 0P.60.80
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Propriedades de permeabilidade e de resistência à umidade"

    - Indivíduo:
        nome: 0P.60.80.01
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência á condensação"

    - Indivíduo:
        nome: 0P.60.80.02
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência ao congelamento e descongelamento"

    - Indivíduo:
        nome: 0P.60.80.03
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência ao gelo"

    - Indivíduo:
        nome: 0P.60.80.04
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade do gás"

    - Indivíduo:
        nome: 0P.60.80.05
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade percentual"

    - Indivíduo:
        nome: 0P.60.80.06
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade magnética"

    - Indivíduo:
        nome: 0P.60.80.07
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência à absorção de umidade"

    - Indivíduo:
        nome: 0P.60.80.08
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Teor de umidade"

    - Indivíduo:
        nome: 0P.60.80.09
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade dos poluentes"

    - Indivíduo:
        nome: 0P.60.80.10
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Porosidade"

    - Indivíduo:
        nome: 0P.60.80.11
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência à unidade ascendente"

    - Indivíduo:
        nome: 0P.60.80.12
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade ao vapor"

    - Indivíduo:
        nome: 0P.60.80.13
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência ao vapor"

    - Indivíduo:
        nome: 0P.60.80.14
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade"

    - Indivíduo:
        nome: 0P.60.80.15
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Absorção de água"

    - Indivíduo:
        nome: 0P.60.80.16
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência à absorção de água"

    - Indivíduo:
        nome: 0P.60.80.17
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência a água"

    - Indivíduo:
        nome: 0P.60.80.18
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência permeabilidade à água"

    - Indivíduo:
        nome: 0P.60.80.19
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Absorção de água pela superfície"

    - Indivíduo:
        nome: 0P.60.90
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Propriedades acústicas"

    - Indivíduo:
        nome: 0P.60.90.01
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Impedância acústica"

    - Indivíduo:
        nome: 0P.60.90.02
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Tempo de reverberação"

    - Indivíduo:
        nome: 0P.60.90.03
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Nivel de ruído"

    - Indivíduo:
        nome: 0P.60.90.04
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Coeficiente de redução de ruido  (NRC)"

    - Indivíduo:
        nome: 0P.60.90.05
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Absorção acústica"

    - Indivíduo:
        nome: 0P.60.90.06
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Absorção do som"

    - Indivíduo:
        nome: 0P.60.90.07
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Média de absorção sonora (SAA)"

    - Indivíduo:
        nome: 0P.60.90.08
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Atenuação do som"

    - Indivíduo:
        nome: 0P.60.90.09
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Densidade de energia sonora"

    - Indivíduo:
        nome: 0P.60.90.10
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Fluxo de energia sonora"

    - Indivíduo:
        nome: 0P.60.90.11
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Frequência do som"

    - Indivíduo:
        nome: 0P.60.90.12
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Isolação acústica"

    - Indivíduo:
        nome: 0P.60.90.13
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Isolação sonora"

    - Indivíduo:
        nome: 0P.60.90.14
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Intensidade do som"

    - Indivíduo:
        nome: 0P.60.90.15
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Isolamento do som"

    - Indivíduo:
        nome: 0P.60.90.16
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Potência sonora"

    - Indivíduo:
        nome: 0P.60.90.17
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Pressão sonora"

    - Indivíduo:
        nome: 0P.60.90.18
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Velocidade do som"

    - Indivíduo:
        nome: 0P.60.90.19
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Reflectância do som"

    - Indivíduo:
        nome: 0P.60.90.20
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Classe de transmissão sonora"

    - Indivíduo:
        nome: 0P.60.90.21
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Inteligibilidade da fala"

    - Indivíduo:
        nome: 0P.70
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Propriedades dos serviços prediais"

    - Indivíduo:
        nome: 0P.70.02
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Propriedades gerais dos serviços prediais"

    - Indivíduo:
        nome: 0P.70.02.01
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Precisão"

    - Indivíduo:
        nome: 0P.70.02.02
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Área de cobertura"

    - Indivíduo:
        nome: 0P.70.02.03
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Capacidade do sistema"

    - Indivíduo:
        nome: 0P.70.02.04
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Componentes"

    - Indivíduo:
        nome: 0P.70.02.05
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Conexões"

    - Indivíduo:
        nome: 0P.70.02.06
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Constituintes"

    - Indivíduo:
        nome: 0P.70.02.07
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Peças"

    - Indivíduo:
        nome: 0P.70.02.08
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Equipamentos do sistema"

    - Indivíduo:
        nome: 0P.70.02.09
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de equipamento"

    - Indivíduo:
        nome: 0P.70.02.10
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Nome do sistema"

    - Indivíduo:
        nome: 0P.70.02.11
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Controles"

    - Indivíduo:
        nome: 0P.70.02.12
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Fator de vazão"

    - Indivíduo:
        nome: 0P.70.02.13
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Configuração do fluxo"

    - Indivíduo:
        nome: 0P.70.02.14
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Direção do fluxo"

    - Indivíduo:
        nome: 0P.70.02.15
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Método de conversão do fluxo"

    - Indivíduo:
        nome: 0P.70.02.16
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Vazão projetada"

    - Indivíduo:
        nome: 0P.70.02.17
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Instrumentação"

    - Indivíduo:
        nome: 0P.70.02.18
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Entradas"

    - Indivíduo:
        nome: 0P.70.02.19
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Saídas"

    - Indivíduo:
        nome: 0P.70.02.20
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Método de perda"

    - Indivíduo:
        nome: 0P.70.02.21
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Modo"

    - Indivíduo:
        nome: 0P.70.02.22
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Número de elementos"

    - Indivíduo:
        nome: 0P.70.02.23
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Conexões de manutenção"

    - Indivíduo:
        nome: 0P.70.02.24
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de sensor"

    - Indivíduo:
        nome: 0P.70.02.25
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Zona do sensor"

    - Indivíduo:
        nome: 0P.70.02.26
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Texto de detalhes do sensor"

    - Indivíduo:
        nome: 0P.70.02.27
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Localização do sensor"

    - Indivíduo:
        nome: 0P.70.02.28
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de sistema"

    - Indivíduo:
        nome: 0P.70.02.29
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de serviço"

    - Indivíduo:
        nome: 0P.70.02.30
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Limitações do sistema"

    - Indivíduo:
        nome: 0P.70.02.31
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Zona"

    - Indivíduo:
        nome: 0P.70.04
        classe: NBR.P.Predial.de.Incêndio
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Incêndio"
          descrição: "Propriedades dos sistemas de proteção contra incêndios"

    - Indivíduo:
        nome: 0P.70.04.01
        classe: NBR.P.Predial.de.Incêndio
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Incêndio"
          descrição: "Classe de proteção contra incêndios"

    - Indivíduo:
        nome: 0P.70.04.02
        classe: NBR.P.Predial.de.Incêndio
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Incêndio"
          descrição: "Tipo de sprinkler"

    - Indivíduo:
        nome: 0P.70.06
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Propriedades de sistemas de tubulação"

    - Indivíduo:
        nome: 0P.70.06.01
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Doméstico de água fria"

    - Indivíduo:
        nome: 0P.70.06.02
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Doméstico de água quente"

    - Indivíduo:
        nome: 0P.70.06.03
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Esgoto"

    - Indivíduo:
        nome: 0P.70.06.04
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Água residual"

    - Indivíduo:
        nome: 0P.70.06.05
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Água pluvial"

    - Indivíduo:
        nome: 0P.70.06.06
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Água dos bombeiros"

    - Indivíduo:
        nome: 0P.70.06.07
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Volume total de líquido na tubulação"

    - Indivíduo:
        nome: 0P.70.06.08
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Número de terminações hidráulicas"

    - Indivíduo:
        nome: 0P.70.08
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Propriedades dos sistemas de climatização"

    - Indivíduo:
        nome: 0P.70.08.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Tipo de sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Eficiência do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Cargas do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga projetada do sistema de climatização por área"

    - Indivíduo:
        nome: 0P.70.08.03.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga efetiva do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Outras cargas projetadas do sistema de climatização por área"

    - Indivíduo:
        nome: 0P.70.08.03.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Outras cargas efetivas do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de aquecimento calculada"

    - Indivíduo:
        nome: 0P.70.08.03.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de aquecimento projetada"

    - Indivíduo:
        nome: 0P.70.08.03.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de resfriamento calculada"

    - Indivíduo:
        nome: 0P.70.08.03.08
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de resfriamento projetada"

    - Indivíduo:
        nome: 0P.70.08.03.09
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de resfriamento da zona"

    - Indivíduo:
        nome: 0P.70.08.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.04.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de fornecimento de ar especificado"

    - Indivíduo:
        nome: 0P.70.08.04.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de fornecimento de ar calculado"

    - Indivíduo:
        nome: 0P.70.08.04.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de fornecimento de ar real"

    - Indivíduo:
        nome: 0P.70.08.04.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do retomo"

    - Indivíduo:
        nome: 0P.70.08.04.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do insuflamento (exaustor) especificado"

    - Indivíduo:
        nome: 0P.70.08.04.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do insuflamento (exaustor) efetivo"

    - Indivíduo:
        nome: 0P.70.08.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Tipo de cálculo de volume de ar"

    - Indivíduo:
        nome: 0P.70.08.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.06.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Unidade de capacidade"

    - Indivíduo:
        nome: 0P.70.08.06.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.06.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade total de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.06.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade sensível de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.06.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Refrigeração latente"

    - Indivíduo:
        nome: 0P.70.08.06.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Taxa de refrigeração de calor sensível"

    - Indivíduo:
        nome: 0P.70.08.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento do ar"

    - Indivíduo:
        nome: 0P.70.08.07.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Unidade de condicionamento"

    - Indivíduo:
        nome: 0P.70.08.07.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento com aquecimento"

    - Indivíduo:
        nome: 0P.70.08.07.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento com refrigeração"

    - Indivíduo:
        nome: 0P.70.08.07.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento com aquecimento e refrigeração"

    - Indivíduo:
        nome: 0P.70.08.07.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Sem condicionamento"

    - Indivíduo:
        nome: 0P.70.08.07.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Ventilado"

    - Indivíduo:
        nome: 0P.70.08.07.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Naturalmente ventilado"

    - Indivíduo:
        nome: 0P.70.08.08
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controles do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.08.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controle de ventilador de ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.08.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controle de bomba de ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.08.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controle de válvula de ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.09
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Coeficiente K"

    - Indivíduo:
        nome: 0P.70.08.10
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Resultados calculados do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.10.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga total de pico de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.10.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Mês e hora de pico de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.10.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de pico de resfriamento sensível"

    - Indivíduo:
        nome: 0P.70.08.10.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Máxima capacidade de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.10.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Pico do fluxo de ar de arrefecimento"

    - Indivíduo:
        nome: 0P.70.08.10.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Pico da carga de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.10.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Pico do fluxo de ar de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.11
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Verificação de cálculos do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.11.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de carga de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de fluxo de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo / carga de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Área / carga de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de carga de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.11.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de fluxo de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.12
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Classe MERV (Minimum Efficiency Reporting Value)"

    - Indivíduo:
        nome: 0P.70.08.13
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fator de coil bypass do fabricante"

    - Indivíduo:
        nome: 0P.70.10
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Propriedades dos sistemas de automação integrada"

    - Indivíduo:
        nome: 0P.70.10.01
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Standard Network Variable Type (SNVT)"

    - Indivíduo:
        nome: 0P.70.10.02
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Atributo control type (gbXML)"

    - Indivíduo:
        nome: 0P.70.10.03
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Unidades de engenharia esperadas"

    - Indivíduo:
        nome: 0P.70.10.04
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Identificação do nó"

    - Indivíduo:
        nome: 0P.70.10.05
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Endereço de domínio"

    - Indivíduo:
        nome: 0P.70.10.06
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Endereço de sub-rede"

    - Indivíduo:
        nome: 0P.70.20
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades dos Sistemas Elétricos"

    - Indivíduo:
        nome: 0P.70.20.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Amperagem"

    - Indivíduo:
        nome: 0P.70.20.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Tensão elétrica"

    - Indivíduo:
        nome: 0P.70.20.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Queda de tensão"

    - Indivíduo:
        nome: 0P.70.20.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fonte elétrica"

    - Indivíduo:
        nome: 0P.70.20.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fator de potência elétrica"

    - Indivíduo:
        nome: 0P.70.20.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Estado do fator de potência elétrica"

    - Indivíduo:
        nome: 0P.70.20.07
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de correntes elétricas"

    - Indivíduo:
        nome: 0P.70.20.07.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Consumo de corrente"

    - Indivíduo:
        nome: 0P.70.20.07.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Densidade de corrente elétrica"

    - Indivíduo:
        nome: 0P.70.20.07.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Corrente verdadeira"

    - Indivíduo:
        nome: 0P.70.20.07.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fase e corrente verdadeiras"

    - Indivíduo:
        nome: 0P.70.20.08
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de cargas elétricas"

    - Indivíduo:
        nome: 0P.70.20.08.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Classificação de carga"

    - Indivíduo:
        nome: 0P.70.20.08.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga verdadeira"

    - Indivíduo:
        nome: 0P.70.20.08.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga equilibrada"

    - Indivíduo:
        nome: 0P.70.20.09
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de painéis elétricos"

    - Indivíduo:
        nome: 0P.70.20.09.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Nome do Painel"

    - Indivíduo:
        nome: 0P.70.20.09.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número do Painel"

    - Indivíduo:
        nome: 0P.70.20.09.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de Pólos"

    - Indivíduo:
        nome: 0P.70.20.09.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número máximo de disjuntores"

    - Indivíduo:
        nome: 0P.70.20.09.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Classificações principais"

    - Indivíduo:
        nome: 0P.70.20.09.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga e fase aparentes"

    - Indivíduo:
        nome: 0P.70.20.10
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de circuitos"

    - Indivíduo:
        nome: 0P.70.20.10.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Nome do circuito"

    - Indivíduo:
        nome: 0P.70.20.10.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número do circuito"

    - Indivíduo:
        nome: 0P.70.20.10.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Nome da carga do circuito"

    - Indivíduo:
        nome: 0P.70.20.10.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Circuito dedicado"

    - Indivíduo:
        nome: 0P.70.20.10.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Tipo de fio"

    - Indivíduo:
        nome: 0P.70.20.10.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Bitola do fio"

    - Indivíduo:
        nome: 0P.70.20.10.07
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores"

    - Indivíduo:
        nome: 0P.70.20.10.08
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores vivos"

    - Indivíduo:
        nome: 0P.70.20.10.09
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores neutros"

    - Indivíduo:
        nome: 0P.70.20.10.10
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores de aterramento"

    - Indivíduo:
        nome: 0P.70.20.11
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demandas estimadas e conectadas"

    - Indivíduo:
        nome: 0P.70.20.11.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda estimada total do ar condicionado"

    - Indivíduo:
        nome: 0P.70.20.11.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Potência de ar condicionado total conectado"

    - Indivíduo:
        nome: 0P.70.20.11.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda estimada total de iluminação"

    - Indivíduo:
        nome: 0P.70.20.11.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Potência total de iluminação conectada"

    - Indivíduo:
        nome: 0P.70.20.11.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda estimada total de potência"

    - Indivíduo:
        nome: 0P.70.20.11.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Potência total conectada"

    - Indivíduo:
        nome: 0P.70.20.11.07
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Outras demandas totais estimadas"

    - Indivíduo:
        nome: 0P.70.20.11.08
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Outros totais conectados"

    - Indivíduo:
        nome: 0P.70.20.11.09
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda total estimada"

    - Indivíduo:
        nome: 0P.70.20.11.10
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Total conectado"

    - Indivíduo:
        nome: 0P.70.20.12
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Constante dielétrica relativa"

    - Indivíduo:
        nome: 0P.70.20.13
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Resistência de aterramento"

    - Indivíduo:
        nome: 0P.70.20.14
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Admitância elétrica"

    - Indivíduo:
        nome: 0P.70.20.15
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Capacitância elétrica"

    - Indivíduo:
        nome: 0P.70.20.16
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga elétrica"

    - Indivíduo:
        nome: 0P.70.20.17
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Densidade de carga elétrica"

    - Indivíduo:
        nome: 0P.70.20.18
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Condutância elétrica"

    - Indivíduo:
        nome: 0P.70.20.19
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Condutividade elétrica"

    - Indivíduo:
        nome: 0P.70.20.20
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Intensidade de campo elétrico"

    - Indivíduo:
        nome: 0P.70.20.21
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Densidade de fluxo elétrico"

    - Indivíduo:
        nome: 0P.70.20.22
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Frequência elétrica"

    - Indivíduo:
        nome: 0P.70.20.23
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Indutância elétrica"

    - Indivíduo:
        nome: 0P.70.20.24
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Isolamento elétrico"

    - Indivíduo:
        nome: 0P.70.20.25
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Diferença de potencial elétrico"

    - Indivíduo:
        nome: 0P.70.20.26
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Relutância elétrica"

    - Indivíduo:
        nome: 0P.70.20.27
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Resistência Elétrica"

    - Indivíduo:
        nome: 0P.70.20.28
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Susceptância elétrica"

    - Indivíduo:
        nome: 0P.70.20.29
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Permissividade elétrica"

    - Indivíduo:
        nome: 0P.70.20.30
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fase elétrica"

    - Indivíduo:
        nome: 0P.70.20.31
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Impedância de entrada"

    - Indivíduo:
        nome: 0P.70.20.32
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Impedância de saída"

    - Indivíduo:
        nome: 0P.70.20.33
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Auto-indutância"

    - Indivíduo:
        nome: 0P.70.20.34
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Estado sólido"

    - Indivíduo:
        nome: 0P.70.20.35
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Conteúdo de surto"

    - Indivíduo:
        nome: 0P.70.30
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Propriedades dos Sistemas de Iluminação"

    - Indivíduo:
        nome: 0P.70.30.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Níveis de iluminação IEEE"

    - Indivíduo:
        nome: 0P.70.30.02
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Iluminação estimada média"

    - Indivíduo:
        nome: 0P.70.30.03
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Lux (*)"

    - Indivíduo:
        nome: 0P.70.30.04
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Ofuscamento"

    - Indivíduo:
        nome: 0P.70.30.05
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Indice de ofuscamento"

    - Indivíduo:
        nome: 0P.70.30.07
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Iluminância"

    - Indivíduo:
        nome: 0P.70.30.08
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Absorção da luz"

    - Indivíduo:
        nome: 0P.70.30.09
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Brilho luminoso"

    - Indivíduo:
        nome: 0P.70.30.10
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Plano de trabalho para cálculo de iluminação"

    - Indivíduo:
        nome: 0P.70.30.11
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Emissão luminosa"

    - Indivíduo:
        nome: 0P.70.30.12
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Exposição luminosa"

    - Indivíduo:
        nome: 0P.70.30.13
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Iluminância da luz"

    - Indivíduo:
        nome: 0P.70.30.14
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Polarização da luz"

    - Indivíduo:
        nome: 0P.70.30.15
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Reflectância da luz"

    - Indivíduo:
        nome: 0P.70.30.16
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Indice de refração da luz"

    - Indivíduo:
        nome: 0P.70.30.17
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Fonte de luz"

    - Indivíduo:
        nome: 0P.70.30.18
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Transmissão de luz"

    - Indivíduo:
        nome: 0P.70.30.19
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Controles de iluminação"

    - Indivíduo:
        nome: 0P.70.30.19.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Identificação do controle de iluminação"

    - Indivíduo:
        nome: 0P.70.30.20
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Luminância"

    - Indivíduo:
        nome: 0P.70.30.20.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Lumens por lâmpada"

    - Indivíduo:
        nome: 0P.70.30.20.02
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Eficiência luminosa"

    - Indivíduo:
        nome: 0P.70.30.20.03
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Fluxo luminoso"

    - Indivíduo:
        nome: 0P.70.30.20.04
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Intensidade luminosa"

    - Indivíduo:
        nome: 0P.70.30.21
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância"

    - Indivíduo:
        nome: 0P.70.30.21.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância do teto"

    - Indivíduo:
        nome: 0P.70.30.21.02
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância da parede"

    - Indivíduo:
        nome: 0P.70.30.21.03
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância do piso"

    - Indivíduo:
        nome: 0P.70.30.21.04
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância solar"

    - Indivíduo:
        nome: 0P.70.30.21.05
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "índice de refletância solar"

    - Indivíduo:
        nome: 0P.70.30.22
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Razão da cavidade do recinto (RCR)"

    - Indivíduo:
        nome: 0P.70.30.23
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Translucência"

    - Indivíduo:
        nome: 0P.70.30.24
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Transparência"

    - Indivíduo:
        nome: 0P.70.30.25
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Opacidade"

    - Indivíduo:
        nome: 0P.70.30.26
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Luz ultravioleta"

    - Indivíduo:
        nome: 0P.70.30.27
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Luz visível"

    - Indivíduo:
        nome: 0P.70.30.28
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Transmitância de luz visível"

    - Indivíduo:
        nome: 0P.70.40
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Propriedades de sistemas de comunicação"

    - Indivíduo:
        nome: 0P.70.40.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Categoria do cabo"

    - Indivíduo:
        nome: 0P.70.40.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Classificação do cabo"

    - Indivíduo:
        nome: 0P.70.40.03
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Certificação do cabo"

    - Indivíduo:
        nome: 0P.70.40.04
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Material do cabo"

    - Indivíduo:
        nome: 0P.70.40.05
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Especificação do cabo"

    - Indivíduo:
        nome: 0P.70.40.06
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Teminações do cabo"

    - Indivíduo:
        nome: 0P.70.40.07
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Tipo de cabo"

    - Indivíduo:
        nome: 0P.70.40.07.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Par trançado sem blindagem (UTP)"

    - Indivíduo:
        nome: 0P.70.40.07.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Par trançado"

    - Indivíduo:
        nome: 0P.70.40.08
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Número de fibras"

    - Indivíduo:
        nome: 0P.70.40.09
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Tipo de fibra"

    - Indivíduo:
        nome: 0P.70.40.09.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Fibra óptica"

    - Indivíduo:
        nome: 0P.70.40.09.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Não condutiva"

    - Indivíduo:
        nome: 0P.70.40.09.03
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Uso geral"

    - Indivíduo:
        nome: 0P.70.40.09.04
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Pleno de comunicação"

    - Indivíduo:
        nome: 0P.70.40.09.05
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Pleno vertical de comunicação"

    - Indivíduo:
        nome: 0P.70.40.10
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Blindagem"

    - Indivíduo:
        nome: 0P.70.40.11
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Escolha do conjunto de sinais"

    - Indivíduo:
        nome: 0P.70.40.12
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Tipo de sinal"

    - Indivíduo:
        nome: 0P.70.40.12.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Banda larga"

    - Indivíduo:
        nome: 0P.70.40.12.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Modulado"

    - Indivíduo:
        nome: 0P.70.40.13
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Relação sinal-ruído"

    - Indivíduo:
        nome: 0P.70.40.14
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Especificação de desempenho de transmissão"

    - Indivíduo:
        nome: 0P.70.50
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Propriedades de sistemas de segurança física e patrimonial"

    - Indivíduo:
        nome: 0P.70.50.01
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Tipo de alarme"

    - Indivíduo:
        nome: 0P.70.50.02
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Código de status"

    - Indivíduo:
        nome: 0P.70.50.03
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Trilha de auditagem"

    - Indivíduo:
        nome: 0P.70.50.04
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Estado do sistema"

    - Indivíduo:
        nome: 0P.70.50.05
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Capacidade da bateria de reserva"

    - Indivíduo:
        nome: 0P.70.50.06
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Ponto de controle"

    - Indivíduo:
        nome: 0P.70.50.07
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Tipo de mostrador"

    - Indivíduo:
        nome: 0P.70.50.08
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Capacidade falha segura"

    - Indivíduo:
        nome: 0P.70.50.09
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Pontos lógicos"

    - Indivíduo:
        nome: 0P.70.50.10
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Tipo de relatório"

    - Indivíduo:
        nome: 0P.70.50.11
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Área reportada"

    - Indivíduo:
        nome: 0P.70.50.12
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Ponto de terminação"

    - Indivíduo:
        nome: 0P.70.50.13
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Registro de horário"

    - Indivíduo:
        nome: 0P.70.60
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Propriedades de sistemas de energia"

    - Indivíduo:
        nome: 0P.70.60.01
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Consumo de energia"

    - Indivíduo:
        nome: 0P.70.60.02
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Demanda de energia"

    - Indivíduo:
        nome: 0P.70.60.03
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Unidade de energia"

    - Indivíduo:
        nome: 0P.70.60.04
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia por unidade área tempo"

    - Indivíduo:
        nome: 0P.70.60.05
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Densidade de energia"

    - Indivíduo:
        nome: 0P.70.60.06
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Eficiência energética"

    - Indivíduo:
        nome: 0P.70.60.06.01
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Medição de eficiência energética"

    - Indivíduo:
        nome: 0P.70.60.06.02
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Verificação da eficiência energética"

    - Indivíduo:
        nome: 0P.70.60.06.03
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Eficiência de água"

    - Indivíduo:
        nome: 0P.70.60.06.04
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Eficiência de combustível"

    - Indivíduo:
        nome: 0P.70.60.07
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Densidade de fluxo de calor"

    - Indivíduo:
        nome: 0P.70.60.08
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Absorção de energia de impacto"

    - Indivíduo:
        nome: 0P.70.60.09
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia potencial"

    - Indivíduo:
        nome: 0P.70.60.10
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Potência de saída"

    - Indivíduo:
        nome: 0P.70.60.11
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Radância"

    - Indivíduo:
        nome: 0P.70.60.12
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Intensidade radiante"

    - Indivíduo:
        nome: 0P.70.60.13
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Irradiação"

    - Indivíduo:
        nome: 0P.70.60.14
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia específica"

    - Indivíduo:
        nome: 0P.70.60.15
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia solar total"

    - Indivíduo:
        nome: 0P.70.60.16
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Reflectância da energia solar total"

---
