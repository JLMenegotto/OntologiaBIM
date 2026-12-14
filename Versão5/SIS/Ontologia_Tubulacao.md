---
type: Tubulacao
título: Arquivo de consulta do tema Tubulacao
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 14/12/2026 12:07:24
---
```yaml

Ontologia:
  Informação:
          DataHora: "14/12/2026 12:02:19"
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

    - Classe: Rede.de.Agua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Fornecedora
      Definição:
        pt: "Sistema urbana de rede de água."
        es: "Sistema de red de agua urbana."
        en: "Urban water network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemWATERSUPPLY ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Substâncias
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Fornecedora
      Definição:
        pt: "Sistema de rede de fornecimento de substâncias (combustíveis, por exemplo)."
        es: "Un sistema de red para el suministro de sustancias (por ejemplo, combustibles)."
        en: "A network system for the supply of substances (e.g. fuels)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemCONVEYING ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Combustíveis
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Fornecedora
      Definição:
        pt: "Sistema de rede de combustíveis."
        es: "Sistema de red de combustible."
        en: "Fuel network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemFUEL ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Operacionalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Fornecedora
      Definição:
        pt: "Sistema de substâncias operacionais (combustíveis, líquidos hospitalares, etc.)."
        es: "Sistema de sustancias operativas (combustibles, fluidos hospitalarios, etc.)."
        en: "System of operational substances (fuels, hospital fluids, etc.)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemOPERATIONAL ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Tormenta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Coletora
      Definição:
        pt: "Sistema urbano de águas pluviais (aguas de tormentas que correm pela superfície urbana)."
        es: "Sistema de agua de lluvia urbana (agua pluvial que corre por la superficie urbana)."
        en: "Urban rainwater system (storm water that runs across the urban surface)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemSTORMWATER ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Agua.Residual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Coletora
      Definição:
        pt: "Sistema de aguas de reciclagem (água que foi afetada negativamente por influência antropogênica)."
        es: "Sistema de reciclaje de agua (agua que ha sido afectada negativamente por influencia antropogénica)."
        en: "Recycling water system (water that has been negatively affected by anthropogenic influence)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemWASTEWATER ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Esgoto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Coletora
      Definição:
        pt: "Sistema urbano de coleta de esgotos."
        es: "Sistema de recogida de aguas residuales urbanas."
        en: "Urban sewage collection system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemSEWAGE ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Descartes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Coletora
      Definição:
        pt: "Sistema de rede de esgoto de substâncias (substâncias especiais, por exemplo)."
        es: "Sistema de alcantarillado para sustancias (por ejemplo, sustancias especiales)."
        en: "Sewage system for substances (special substances, for example)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDISPOSAL ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Hospitalares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Fluídos
        Niv4: Rede.Coletora
      Definição:
        pt: "Sistema de rede de gás ou líquido hospitalar."
        es: "Sistema de red de gas o líquido del hospital."
        en: "Hospital gas or liquid network system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemHAZARDOUS ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Rede.de.Alta.Tensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Transmissora
      Definição:
        pt: "Linha elétrica de transmissão de Alta Tensão com mais de 69 kV."
        es: "Línea de transmisión de alta tensión con más de 69 kV."
        en: "High Voltage transmission power line with more than 69 kV."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.MT.Aérea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Transmissora
      Definição:
        pt: "Rede elétrica aérea de Média Tensão entre 1 kV e 69 kV."
        es: "Red eléctrica aérea de media tensión entre 1 kV y 69 kV."
        en: "Medium Voltage overhead power grid between 1 kV and 69 kV."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.MT.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Transmissora
      Definição:
        pt: "Rede elétrica subterrânea de Média Tensão entre 1 kV e 69 kV."
        es: "Red eléctrica subterránea de media tensión entre 1 kV y 69 kV."
        en: "Medium Voltage underground electrical network between 1 kV and 69 kV."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.BT.Aérea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Transmissora
      Definição:
        pt: "Rede elétrica aérea de Baixa Tensão até 1.000 volts (1Kv)."
        es: "Red eléctrica aérea de baja tensión de hasta 1.000 voltios (1 Kv)."
        en: "Low Voltage overhead power grid up to 1,000 volts (1Kv)."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.BT.Subterrânea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Transmissora
      Definição:
        pt: "Rede elétrica subterrânea de Baixa Tensão até 1.000 volts (1Kv)."
        es: "Red eléctrica subterránea de baja tensión de hasta 1.000 voltios (1Kv)."
        en: "Low Voltage underground electrical network up to 1,000 volts (1Kv)."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemCATENARY_SYSTEM ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.Iluminação.Pública
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Iluminação
      Definição:
        pt: "Rede iluminação pública urbana."
        es: "Red de iluminación pública urbana (red eléctrica)."
        en: "Urban public lighting electrical network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTING ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.Sinalização.Pública
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Elétricas
        Niv4: Rede.Iluminação
      Definição:
        pt: "Rede sinalização pública urbana (Sinais de trânsito e totems)."
        es: "Red de señalización pública urbana (red eléctrica de semáforos y tótems)."
        en: "Urban public signaling electrical network (traffic signals and totems)."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemSIGNAL ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.de.Fibra.Ótica.Aérea
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Aérea
      Definição:
        pt: "Rede de fibra ótica aérea."
        es: "Red de fibra óptica aérea."
        en: "Aerial Fiber Optic Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Aérea.de.Telefonia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Aérea
      Definição:
        pt: "Rede de telefonia aérea."
        es: "Red de telefonía aérea."
        en: "Air telephone network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Aérea.de.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Aérea
      Definição:
        pt: "Rede de dados aérea."
        es: "Red lógica de sobrecarga de datos."
        en: "Network data overhead logic."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemDATA ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Aérea.de.Net.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Aérea
      Definição:
        pt: "Rede Internet fixa aérea."
        es: "Red de Internet fija aérea."
        en: "Aerial Fixed Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemFIXEDTRANSMISSIONNETWORK ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Aérea.de.Net.Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Aérea
      Definição:
        pt: "Rede Internet móvel aérea."
        es: "Red de Internet móvil aérea."
        en: "Aerial Mobile Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemMOBILENETWORK ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Subte.de.Fibra.Ótica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Subterrânea
      Definição:
        pt: "Rede de telefonia subterrânea."
        es: "Red de telefonía subterránea."
        en: "Underground telephone network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Subte.de.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Subterrânea
      Definição:
        pt: "Rede de dados subterrânea."
        es: "Red de datos subterránea en fibra óptica."
        en: "Network data underground logic."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemDATA ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Subte.de.Net.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Subterrânea
      Definição:
        pt: "Rede Internet fixa subterrânea."
        es: "Red de Internet fija subterránea."
        en: "Underground Fixed Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemFIXEDTRANSMISSIONNETWORK ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Rede.Subte.de.Net.Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Urbanas
        Niv3: Redes.Telecom
        Niv4: Rede.Subterrânea
      Definição:
        pt: "Rede Internet móvel subterrânea."
        es: "Red de Internet móvil subterránea."
        en: "Underground Mobile Internet Network."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemMOBILENETWORK ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Sistema.de.Agua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Alimentador
      Definição:
        pt: "Sistema de alimentação predial de água potável."
        es: "Sistema de suministro de agua potable en la calle."
        en: "Street drinking water supply system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDOMESTICCOLDWATER ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Agua.Fria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Alimentador
      Definição:
        pt: "Sistema de distribuição predial de água fria."
        es: "Sistema de distribución de agua fría del edificio."
        en: "Cold water distribution system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDOMESTICCOLDWATER ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Agua.Quente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Alimentador
      Definição:
        pt: "Sistema de distribuição predial de água quente."
        es: "Sistema de distribución de agua caliente del edificio."
        en: "Hot water distribution system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDOMESTICHOTWATER ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Gas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Alimentador
      Definição:
        pt: "Sistema de tubulação predial de gás."
        es: "Sistema de distribución de gas del edificio."
        en: "Gas piping system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Alimentador
      Definição:
        pt: "Sistema de elétrica predial."
        es: "Sistema de distribución eléctrica del edificio."
        en: "Building electrical system."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemELECTRICAL ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Sistema.de.Dados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Alimentador
      Definição:
        pt: "Sistema de dados predial."
        es: "Sistema de distribución de datos del edificio."
        en: "Building data system."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemDATA ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Sistema.de.Esgoto.Primário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Coletor
      Definição:
        pt: "Sistema de esgoto primário predial."
        es: "Sistema de desagüe primario del edificio."
        en: "Building primary sewage system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDISPOSAL ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Esgoto.Secundário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Coletor
      Definição:
        pt: "Sistema de esgoto secundário predial."
        es: "Sistema de desagüe secundario del edificio."
        en: "Building secondary sewage system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDISPOSAL ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Gordura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Coletor
      Definição:
        pt: "Sistema de esgoto de gorduras predial."
        es: "Sistema de desagüe de gorduras del edificio."
        en: "Building secondary sewage system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDISPOSAL ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Coletor
      Definição:
        pt: "Sistema de ventilação do esgoto predial."
        es: "Sistema de ventilación de desagües del edificio."
        en: "Building sewer ventilation system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemVENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Coletor
      Definição:
        pt: "Sistema de coletores predial de água de chuva (agua de chuva que cai diretamente sobre uma parcela)."
        es: "Sistema de colecta de agua de lluvia (agua de lluvia que cae directamente sobre una parcela)."
        en: "Rainwater piping system (rainwater that falls directly on a plot)."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemRAINWATER ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.de.Aterramento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Protetor
      Definição:
        pt: "Sistema de aterramento predial."
        es: "Sistema de toma de tierra."
        en: "Grounding system."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemEARTHING ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Sistema.de.Pararaios
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Sistemas.Prediais
        Niv4: Sistema.Protetor
      Definição:
        pt: "Sistema de pararaios predial."
        es: "Sistema de pararrayos."
        en: "Lightning rod system."
      Elementos:
        categoria.revit: "[ OST_ElecDistributionSys ]"
        classe.ifc: "[ IfcDistributionSystemLIGHTNINGPROTECTION ]"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: Abraçadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Acessorios
        Niv4: Acessório
      Definição:
        pt: "Acessório tipo abraçadeira para pendurar a tubulação."
        es: "Accesorio tipo abrazadera para colgar la tubería."
        en: "Clamp type accessory to hang the pipe."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessoryBRACKET ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Haste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Acessorios
        Niv4: Acessório
      Definição:
        pt: "Acessório tipo haste de manobra."
        es: "Accesorio tipo varilla de maniobra."
        en: "Maneuvering rod type accessory."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Volante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Acessorios
        Niv4: Acessório
      Definição:
        pt: "Acessório tipo volante de manobra."
        es: "Tipo accesorio tipo volante."
        en: "Steering wheel type accessory."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.Euro20
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula de saneamento básico Linha Euro 20."
        es: "Línea Euro 20 de válvula básica de saneamiento."
        en: "Basic sanitation valve Euro 20 line."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.Borboleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula é usada em sistema de distribuição de canalização para serviços de construção."
        es: "La válvula se utiliza en sistemas de distribución de fontanería para servicios de construcción."
        en: "Valve is used in plumbing distribution system for construction services."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Globo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que fecha o fluxo numa tubulação."
        es: "Válvula que cierra el flujo en una tubería."
        en: "Valve that shuts off the flow in a pipeline."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Vácuo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que se abre para admitir ar quando a pressão desce abaixo da pressão atmosférica."
        es: "Válvula que se abre para admitir aire cuando la presión baja por debajo de la presión atmosférica."
        en: "Valve that opens to admit air when the pressure drops below atmospheric pressure."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Desvio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que permite a troca de fluxo entre tubulações (3 ou 4 portas)."
        es: "Válvula que permite el intercambio de flujo entre tuberías (3 o 4 puertos)."
        en: "Valve that allows the flow exchange between pipes (3 or 4 ports)."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Retenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que permite que a água flua em apenas uma direção e é fechada quando não há fluxo (2 portas)."
        es: "Válvula que permite que el agua fluya solo en una dirección y se cierra cuando no hay flujo (2 puertos)."
        en: "Valve that allows water to flow in only one direction and is closed when there is no flow (2 ports)."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Isolamento 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula usada para facilitar o comissionamento de sistema (2 portas)."
        es: "Válvula utilizada para facilitar la puesta en marcha del sistema (2 puertos)."
        en: "Valve used to facilitate system commissioning (2 ports)."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Fluxo 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que permite que o fluxo seja desviado de um ramo de uma tubulação para outro (3 portas)."
        es: "Válvula que permite desviar el flujo de una rama de una tubería a otra (3 puertos)."
        en: "Valve that allows flow to be diverted from one branch of a pipe to another (3 ports)."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Antirrefluxo.Dupla
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Conjunto que incorpora duas válvulas usadas para evitar o refluxo."
        es: "Un conjunto que incorpora dos válvulas que se usan para evitar el reflujo de combustible."
        en: "Set that incorporates two valves used to prevent backflow."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Regulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula usada para facilitar a regulação do fluxo de fluidos num sistema."
        es: "Válvula utilizada para facilitar la regulación del flujo de fluidos en un sistema."
        en: "Valve used to facilitate the regulation of fluid flow in a system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Descarga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que libera uma quantidade predeterminada de água para limpar um vaso sanitário, mictório, etc."
        es: "Válvula que libera una cantidad predeterminada de agua para limpiar un inodoro, urinario, etc."
        en: "Valve that releases a predetermined amount of water to clean a toilet, urinal, etc."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula usada para controlar o fluxo de gás."
        es: "Válvula usada para controlar el flujo de gas."
        en: "Valve used to control the flow of gas."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Torneira de gás é normalmente usada para ventilar ou descarregar gás de um sistema."
        es: "El grifo de gas se utiliza normalmente para ventilar o expulsar gas de un sistema."
        en: "Gas faucet is typically used to vent or discharge gas from a system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.Ventosa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula usada para liberar ar de um tubo ou conexão."
        es: "Válvula utilizada para liberar aire de una tubería o accesorio."
        en: "Valve used to release air from a pipe or fitting."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.Ventosa.Tríplice
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que permite misturar o fluxo de dois ramais de uma tubulação (3 portas)."
        es: "Válvula que permite mezclar el flujo de dos ramas de un tubo (3 puertos)."
        en: "Valve that allows mixing the flow of two branches of a pipe (3 ports)."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Pressão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que reduz a pressão de um fluido imediatamente a jusante de sua posição numa tubulação."
        es: "Una válvula que reduce la presión de un fluido inmediatamente aguas abajo de su posición en una tubería."
        en: "A valve that reduces the pressure of a fluid immediately downstream of its position in a pipeline."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Alívio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula carregada por mola ou peso que descarrega automaticamente para um local seguro o fluido."
        es: "Válvula cargada con muelle o peso que descarga automáticamente el fluido a un lugar seguro."
        en: "Spring or weight‑loaded valve that automatically discharges the fluid to a safe location."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Controle
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula usada para facilitar a regulação do fluxo de fluido num sistema."
        es: "Válvula utilizada para facilitar la regulación del flujo de fluidos en un sistema."
        en: "Valve used to facilitate the regulation of fluid flow in a system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Purga
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula usada para remover fluido de sistema de tubulação."
        es: "Válvula utilizada para extraer fluido del sistema de tuberías."
        en: "Valve used to remove fluid from piping system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Válvula.de.Purga.Vapor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Reguladores
        Niv4: Válvula
      Definição:
        pt: "Válvula que restringe o fluxo de vapor, permitindo a passagem dos condensados."
        es: "Válvula que restringe el flujo de vapor, permitiendo que el condensado pase."
        en: "Valve that restricts the flow of steam, allowing condensate to pass through."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ralo.Seco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Terminais
        Niv4: Ralo
      Definição:
        pt: "Ralo simples sem sifão para coletar agua de chuveiros e direcionar para um ralo sifonado."
        es: "Desagüe sencillo sin sifón para recoger el agua de las duchas y dirigirla a un desagüe sifonado."
        en: "Simple drain without siphon to collect water from showers and direct it to a siphoned drain."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ralo.Sifonado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Terminais
        Niv4: Ralo
      Definição:
        pt: "Ralo que possui um sifão interno que forma o chamado fecho hídrico."
        es: "Drenaje que tiene un sifón interno que forma el llamado cierre de agua."
        en: "Drain that has an internal siphon that forms the so-called water closure."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ralo.Sifonado.Prolongado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Terminais
        Niv4: Ralo
      Definição:
        pt: "Ralo que possui um sifão interno que forma o chamado fecho hídrico e uma extensão para contrapisos profundos."
        es: "Un desagüe que tiene un sifón interno que forma el llamado cierre de agua y una extensión para los subsuelos profundos."
        en: "Drain that has an internal siphon that forms the so-called water closure and an extension for deep subfloors."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ralo.Pluvial.Hemisfêrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Terminais
        Niv4: Ralo
      Definição:
        pt: "Ralo com grelha de drenagem de formato de meia esfera (cúpula), para facilitar o escoamento da água pluvial e evitar entupimentos causados por folhas, resíduos sólidos ou objetos maiores."
        es: "Drenar con una rejilla de drenaje de media esfera (cúpula), para facilitar el drenaje del agua de lluvia y evitar obstrucciones causadas por hojas, residuos sólidos u objetos más grandes."
        en: "Drain with half-sphere (dome) drainage grid, to facilitate the drainage of rainwater and avoid clogs caused by leaves, solid residues or larger objects."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ralo.Lineal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Terminais
        Niv4: Ralo
      Definição:
        pt: "Ralo sem sifão em formato retangular e alongado. Instalado rente ao piso pode ter diversos comprimentos, adaptando-se ao espaço disponível."
        es: "Desagüe sin sifón en forma rectangular y alargada. Instalado a ras con el suelo, puede tener diferentes longitudes, adaptándose al espacio disponible."
        en: "Drain without siphon in rectangular and elongated shape. Installed flush with the floor, it can have different lengths, adapting to the available space."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Caixa.Areia.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Caixa.Pluvial
      Definição:
        pt: "Caixa utilizada nos condutores horizontais destinadas a recolher detritos por deposição. NBR 10844."
        es: "Caja utilizada en conductores horizontales destinada a recoger residuos mediante deposición. NBR 10844."
        en: "Box used in horizontal conductors intended to collect debris by deposition. NBR 10844."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tanque.de.Atenuação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Caixa.Pluvial
      Definição:
        pt: "Caixa utilizada nos condutores horizontais destinadas a armazenar água e liberá-la lentamente para imitar os padrões naturais de fluxo."
        es: "Caja utilizada en los conductores horizontales destinada a almacenar agua y liberarla lentamente para imitar patrones naturales de flujo."
        en: "Box used in the horizontal conductors intended to store water and release it slowly to mimic natural flow patterns."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tanque.de.Detenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Caixa.Pluvial
      Definição:
        pt: "Caixa utilizada nos condutores horizontais destinadas a armazenar água temporariamente e liberá-la em uma taxa controlada."
        es: "Caja utilizada en los conductores horizontales destinada a almacenar agua temporalmente y liberarla a una velocidad controlada."
        en: "Box used in the horizontal conductors intended to temporarily store water and release it at a controlled rate."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Caixa.de.Gordura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Caixa.Esgoto
      Definição:
        pt: "Caixa utilizada nos condutores horizontais destinadas a retér óleos e gorduras por decantação antes que alcancem a rede principal, evitando entupimentos."
        es: "Caja utilizada en conductores horizontales destinada a retener aceites y grasas por decantación antes de que lleguen a la red principal, evitando obstrucciones."
        en: "Box used in horizontal conductors intended to retain oils and fats by decantation before they reach the main network, avoiding clogging."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Caixa.de.Inspecção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Caixa.Esgoto
      Definição:
        pt: "Caixa utilizada nos condutores horizontais destinadas a permitir o acesso às tubulações para manutenção e verificação."
        es: "Caja utilizada en los conductores horizontales destinada a permitir el acceso a las tuberías para mantenimiento y comprobación."
        en: "Box used in the horizontal conductors intended to allow access to the pipes for maintenance and checking."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Caixa.de.Passagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Caixa.Esgoto
      Definição:
        pt: "Caixa utilizada nos condutores horizontais destinadas a interligar trechos da tubulação e direcionar o traçado."
        es: "Caja utilizada en conductores horizontales destinada a interconectar secciones de la tubería y dirigir la ruta."
        en: "Box used in horizontal conductors intended to interconnect sections of the pipe and direct the route."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcWasteTerminal ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Flexível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Segmentos flexível de tubo."
        es: "Segmentos flexibles de tubería."
        en: "Flexible pipe segments."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentFLEXIBLESEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Rígido
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Segmento rígido de tubulação."
        es: "Segmento rígido de tubería."
        en: "Rigid pipe segment."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentRIGIDSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Rígido.PB
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Tubo ponta e bolsa."
        es: "Punta de tubo y bolsa."
        en: "Tube tip and bag."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentRIGIDSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Rígido.PF
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Tubo ponta e flange."
        es: "Punta y brida del tubo."
        en: "Tube tip and flange."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentRIGIDSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Rígido.FF
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Tubo flange e flange."
        es: "Brida y brida de tubería."
        en: "Pipe flange and flange."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentRIGIDSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Rígido.PP
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Tubo ponta e ponta."
        es: "Punta y punta de tubo."
        en: "Tube tip and tip."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentRIGIDSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tubo.Rígido.RR
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Tubo
      Definição:
        pt: "Tubo rosca e rosca."
        es: "Hilo y rosco de tubería."
        en: "Pipe thread and thread."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegmentRIGIDSEGMENT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.90.Com.Pé
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação 90° com pé usada na base de uma coluna de descarga vertical."
        es: "Conexión utilizada para cambiar la dirección del tubo de 90° con el pie en la base de una columna de descarga vertical."
        en: "Connection used to change the direction of the 90° tubing with foot used at the base of a vertical discharge column."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.90.Com.Visita
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação 90° com visita."
        es: "La conexión se utiliza para cambiar la dirección de la tubería de 90° con la visita."
        en: "Connection used to change the direction of the 90° pipe with visit."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.90.Curta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação 90° curta."
        es: "La conexión se utiliza para cambiar la dirección del tubo 90° corto."
        en: "Connection used to change the direction of the tubing 90° short."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.90.Longa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação 90° longa."
        es: "La conexión se utiliza para cambiar la dirección del tubo a 90° de longitud."
        en: "Connection used to change the direction of the tubing 90° long."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.90
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação a 90°."
        es: "La conexión se utiliza para cambiar la dirección de la tubería a 90°."
        en: "Connection used to change the direction of the pipe at 90°."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.45
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação a 45°."
        es: "Conexión usada para cambiar la dirección de la tubería a 45°."
        en: "Connection used to change the direction of the pipe at 45°."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.22
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação a 22.5°."
        es: "La conexión se usa para cambiar la dirección de la tubería a 22,5°."
        en: "Connection used to change the direction of the pipe at 22.5°."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Curva.11
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão utilizada para mudar a direção da tubulação a 11.25°."
        es: "La conexión se utiliza para cambiar la dirección de la tubería a 11,25°."
        en: "Connection used to change the direction of the pipe to 11.25°."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Luva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão usada para unir duas peças do mesmo diámetro."
        es: "Conexión utilizada para unir dos piezas del mismo diámetro."
        en: "Connection used to join two pieces of the same diameter."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Luva.de.Correr
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão usada normalmente para reparar um tubo."
        es: "Un accesorio que normalmente se usa para reparar una tubería."
        en: "Fitting normally used to repair a pipe."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingBEND ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Té
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão usada para redistribuir o fluxo e/ou alterar diámetros."
        es: "Conexión utilizada para redistribuir el flujo y/o cambiar los diámetros."
        en: "Connection used to redistribute flow and/or change diameters."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingJUNCTION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Cruzeta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão usada para redistribuir o fluxo e/ou alterar diámetros."
        es: "Conexión utilizada para redistribuir el flujo y/o cambiar los diámetros."
        en: "Connection used to redistribute flow and/or change diameters."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingJUNCTION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão usada para redistribuir o fluxo e/ou alterar diámetros."
        es: "Conexión utilizada para redistribuir el flujo y/o cambiar los diámetros."
        en: "Connection used to redistribute flow and/or change diameters."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingJUNCTION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Redução.Concêntrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão que tem normalmente duas juntas de tamanhos diferentes. Posicionadas concêntricas no eixo da peça."
        es: "Conexión que normalmente tiene dos uniones de diferentes tamaños. Posicionada concéntricamente sobre el eje de la pieza."
        en: "Connection that usually has two joints of different sizes. Positioned concentrically on the axis of the part."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingTRANSITION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Redução.Excêntrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão que tem normalmente duas juntas de tamanhos diferentes. Posicionadas excêntricas no eixo da peça."
        es: "Conexión que normalmente tiene dos uniones de diferentes tamaños. Posicionada excéntrica sobre el eje de la pieza de trabajo."
        en: "Connection that usually has two joints of different sizes. Positioned eccentrically on the axis of the workpiece."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingTRANSITION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Transição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexões de tubulação que permitem alterar as conexões ou materiais."
        es: "Conexiones de tubería que permiten cambiar las conexiones o los materiales."
        en: "Pipe connections that allow you to change the connections or materials."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingTRANSITION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Cap
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexões de fechamento da tubulação."
        es: "Conexiones de cierre de tuberías."
        en: "Pipe closing connections."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingOBSTRUCTION ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Entrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão de entrada, normalmente desconectado numa porta e conectado a sistema de distribuição de fluxo."
        es: "Conexión de entrada, normalmente desconectada en un puerto y conectada a un sistema de distribución de flujo."
        en: "Inlet connection, usually disconnected into a port and connected to a flow distribution system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingENTRY ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Saída
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Traçados
        Niv4: Conexão
      Definição:
        pt: "Conexão de saída, normalmente desconectado numa porta e conectado a sistema de distribuição de fluxo."
        es: "Conexión de salida, normalmente desconectada en un puerto y conectada a un sistema de distribución de flujo."
        en: "Output connection, usually disconnected into a port and connected to a flow distribution system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFittingEXIT ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Elástica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta elástica tipo JGS para tubos de FoFo."
        es: "Junta elástica tipo JGS de tuberías FoFo."
        en: "JGS type elastic joint of FoFo pipes."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Flangeada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta flangeada."
        es: "Junta con brida."
        en: "Flanged joint."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Mecânica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta travada mecanicamente tipo JM de tubos de FoFo."
        es: "Junta mecánicamente bloqueada tipo JM de tuberías FoFo."
        en: "Mechanically locked joint type JM of FoFo pipes."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Pressão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta de pressão."
        es: "Junta de presión."
        en: "Pressure gasket."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Roscável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta roscável."
        es: "Articulación roscada."
        en: "Threaded joint."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.SMU
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta com abraçadeira linha SMU da Saint Gobain."
        es: "Junta con línea SMU de abrazadera de Saint Gobain."
        en: "Gasket with clamp SMU line from Saint Gobain."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Soldável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta soldável."
        es: "Articulación soldable."
        en: "Weldable joint."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.TermoFusão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta soldável por termofusão."
        es: "Junta soldable por termofusión."
        en: "Weldable joint by thermofusion."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Travada.Externa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta travada externamente tipo JTE de tubos de FoFo.."
        es: "Junta bloqueada externamente tipo JTE de tuberías FoFo..."
        en: "Externally locked joint type JTE of FoFo pipes.."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Junta.Travada.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Prediais
        Niv3: Uniões
        Niv4: Junta
      Definição:
        pt: "Junta travada internamente tipo JTI de tubos de FoFo."
        es: "Junta JTI de tubería FoFo con bloqueo interno."
        en: "Internally locked joint type JTI of FoFo pipes."
      Elementos:
        categoria.revit: "[ OST_PipeConnections ]"
        classe.ifc: "[ IfcPipeFittingCONNECTOR ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Gasoduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Industriais
        Niv3: Complexos.de.Dutos
        Niv4: Duto.de.Transporte
      Definição:
        pt: "Transporta gás natural ou gases industriais."
        es: "Transporta gas natural o gases industriales."
        en: "It transports natural gas or industrial gases."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Oleoduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Industriais
        Niv3: Complexos.de.Dutos
        Niv4: Duto.de.Transporte
      Definição:
        pt: "Transporta petróleo bruto ou derivados como gasolina, diesel, querosene, nafta. Pode transportar também biocombustíveis como etanol e biodiesel."
        es: "Transporta crudo o derivados como gasolina, diésel, queroseno y nafta. También puede transportar biocombustibles como etanol y biodiésel."
        en: "It transports crude oil or derivatives such as gasoline, diesel, kerosene, naphtha. It can also transport biofuels such as ethanol and biodiesel."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Mineroduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Industriais
        Niv3: Complexos.de.Dutos
        Niv4: Duto.de.Transporte
      Definição:
        pt: "Transporta polpas minerais (minério de ferro, fosfato, sal-gema) misturadas com água."
        es: "Transporta lodos minerales (mineral de hierro, fosfato, sal gema) mezclados con agua."
        en: "It transports mineral slurries (iron ore, phosphate, rock salt) mixed with water."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Carboduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Industriais
        Niv3: Complexos.de.Dutos
        Niv4: Duto.de.Transporte
      Definição:
        pt: "Transporta especificamente carvão mineral."
        es: "Transporta específicamente carbón."
        en: "It specifically transports coal."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Poliduto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Redes.Industriais
        Niv3: Complexos.de.Dutos
        Niv4: Duto.de.Transporte
      Definição:
        pt: "Transporta diferentes líquidos (óleo diesel, biodiesel, etanol, gasolina) na mesma tubulação."
        es: "Transporta diferentes líquidos (gasóleo, biodiésel, etanol, gasolina) en la misma oleoducción."
        en: "It transports different liquids (diesel oil, biodiesel, ethanol, gasoline) in the same pipeline."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sistema.ArCondicionado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Avac
        Niv4: Sistema.Avac
      Definição:
        pt: "Sistema de ar condicionado."
        es: "Sistema de aire acondicionado."
        en: "Air conditioning system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Exaustão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Avac
        Niv4: Sistema.Avac
      Definição:
        pt: "Sistema de exaustão do ar interno."
        es: "Sistema interno de extracción de aire."
        en: "Internal air exhaust system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Avac
        Niv4: Sistema.Avac
      Definição:
        pt: "Sistema de ventilação do ar interno."
        es: "Sistema de ventilación interna de aire."
        en: "Internal air ventilation system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Esgoto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Esgotos
        Niv4: Sistema.Esgoto
      Definição:
        pt: "Sistema de esgoto."
        es: "Sistema de alcantarillado."
        en: "Sewage system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Esgoto.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Esgotos
        Niv4: Sistema.Esgoto
      Definição:
        pt: "Sistema de ventilação do esgoto."
        es: "Sistema de ventilación de alcantarillado."
        en: "Sewer ventilation system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Gás.Doméstico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Gás
        Niv4: Sistema.Gás
      Definição:
        pt: "Sistema de gás doméstico."
        es: "Sistema de gas doméstico."
        en: "Home gas system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Gás.Hospitalar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Gás
        Niv4: Sistema.Gás
      Definição:
        pt: "Sistema de gases hospitalares."
        es: "Sistema de gas del hospital."
        en: "Hospital gas system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Agua.Fria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Hidráulicos
        Niv4: Sistema.Hidráulico
      Definição:
        pt: "Sistema de água fria doméstica."
        es: "Sistema doméstico de agua fría."
        en: "Domestic cold water system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Agua.Quente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Hidráulicos
        Niv4: Sistema.Hidráulico
      Definição:
        pt: "Sistema de água quente doméstica."
        es: "Sistema de agua caliente doméstica."
        en: "Domestic hot water system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Hidráulicos
        Niv4: Sistema.Hidráulico
      Definição:
        pt: "Sistema de águas pluviais."
        es: "Sistema de agua de lluvia."
        en: "Rainwater system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Ativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Incêndio
        Niv4: Sistema.Incêndio
      Definição:
        pt: "Sistema ativo de combate a incêndio."
        es: "Sistema activo de extinción de incendios."
        en: "Active firefighting system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sistema.Passivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Sistemas.Prediais
        Niv3: Sistemas.Incêndio
        Niv4: Sistema.Incêndio
      Definição:
        pt: "Sistema passivo de combate a incêndio."
        es: "Sistema pasivo de extinción de incendios."
        en: "Passive firefighting system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Amortecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.AntiVibração
        Niv4: Elemento.Damper
      Definição:
        pt: "Amortecedor normalmente participa de sistema de distribuição de dutos hvac e é usado para controlar ou modular."
        es: "El amortiguador generalmente participa en el sistema de distribución de conductos de HVAC y se usa para controlar o modular."
        en: "Damper typically participates in HVAC duct distribution system and is used to control or modulate."
      Elementos:
        categoria.revit: "[ OST_VibrationDampers ]"
        classe.ifc: "[ IfcDamper ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Vibração.Amortecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.AntiVibração
        Niv4: Elemento.Damper
      Definição:
        pt: "Amortecedor de vibração é um dispositivo usado para minimizar os efeitos de vibração numa estrutura."
        es: "El amortiguador de vibraciones es un dispositivo utilizado para minimizar los efectos de la vibración en una estructura."
        en: "Vibration damper is a device used to minimize the effects of vibration on a structure."
      Elementos:
        categoria.revit: "[ OST_VibrationDampers ]"
        classe.ifc: "[ IfcVibrationDamper ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Vibração.Isolador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.AntiVibração
        Niv4: Elemento.Damper
      Definição:
        pt: "Isolador de vibração é um dispositivo usado para minimizar os efeitos de transmissibilidade de vibrações."
        es: "El aislador de vibraciones es un dispositivo utilizado para minimizar los efectos de transmisibilidad de las vibraciones."
        en: "Vibration isolator is a device used to minimize the transmissibility effects of vibrations."
      Elementos:
        categoria.revit: "[ OST_VibrationIsolators ]"
        classe.ifc: "[ IfcVibrationIsolator ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Sensor é um dispositivo que mede uma quantidade física e a converte num sinal que pode ser lido. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un sensor es un dispositivo que mide una cantidad física y la convierte en una señal que se puede leer."
        en: "A sensor is a device that measures a physical quantity and converts it into a signal that can be read. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensor ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Monóxido.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta monóxido de carbono. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta monóxido de carbono."
        en: "A device that identifies or detects carbon monoxide. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCOSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Dióxido.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta dióxido de carbono. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta el dióxido de carbono."
        en: "A device that identifies or detects carbon dioxide. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCO2SENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Condutância
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que detecta ou detecta condutância elétrica. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que detecta o detecta la conductancia eléctrica."
        en: "A device that detects or detects electrical conductance. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCONDUCTANCESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Contato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou detecta contato, como para detectar se uma porta está fechada. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que detecta o detecta el contacto, por ejemplo, para detectar si una puerta está cerrada."
        en: "A device that senses or detects contact, such as to detect if a door is closed. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorCONTACTSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Sismos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que sente ou detecta a onda sísmica e mede a intensidade sísmica em caso de terremoto. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o detecta la onda sísmica y mide la intensidad sísmica en caso de terremoto."
        en: "A device that senses or detects the seismic wave and measures the seismic intensity in the event of an earthquake. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorEARTHQUAKESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo detector combinado (multi-critério). Pode detectar presença de calor, fogo e fumaça. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo detector combinado (multicriterio). Puede detectar la presencia de calor, fuego y humo."
        en: "Combined detector device (multi-criteria). It can detect the presence of heat, fire and smoke. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFIRESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Fluxo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta fluxo num fluido. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que identifica o detecta el flujo en un fluido."
        en: "A device that identifies or detects flow in a fluid. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFLOWSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Detecção.Objeto.Estranho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que sente ou detecta objetos estranhos que interferem com a rede de energia. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que detecta o detecta objetos extraños que interfieren con la red eléctrica."
        en: "A device that senses or detects foreign objects that interfere with the power grid. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFOREIGNOBJECTDETECTIONSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Geada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta congelamento numa janela. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta la congelación en una ventana."
        en: "Device that identifies or detects freezing in a window. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorFROSTSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que detecta ou detecta concentração de gás (exceto CO2). Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o detecta la concentración de gases (distintos del CO2)."
        en: "A device that detects or detects gas concentration (except CO2). Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorGASSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Calor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta calor. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que identifica o detecta el calor."
        en: "A device that identifies or detects heat. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorHEATSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Umidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta umidade. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta humedad."
        en: "Device that identifies or detects moisture. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorHUMIDITYSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Identificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que lê uma etiqueta, como para obter acesso a uma porta ou elevador. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que lee una etiqueta, como para acceder a una puerta o ascensor."
        en: "A device that reads a label, such as to gain access to a door or elevator. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorIDENTIFIERSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Concentração.de.Íons
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que sente ou detecta a concentração de íon, como para medir a dureza da água. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta la concentración de iones, por ejemplo, para medir la dureza del agua."
        en: "A device that senses or detects the concentration of ion, such as to measure the hardness of water. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorIONCONCENTRATIONSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Nível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou detecta o nível de preenchimento, como para um tanque. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que detecta o detecta el nivel de llenado, como en el caso de un tanque."
        en: "A device that senses or detects the fill level, such as for a tank. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorLEVELSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Luz
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta luz. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que identifica o detecta la luz."
        en: "A device that identifies or detects light. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorLIGHTSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Umidade.do.Solo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que sente ou detecta umidade. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o detecta humedad."
        en: "Device that senses or detects moisture. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorMOISTURESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Movimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta movimento. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que identifica o detecta movimiento."
        en: "A device that identifies or detects motion. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorMOVEMENTSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Obstáculo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que detecta ou detecta quaisquer obstáculos. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o detecta cualquier obstáculo."
        en: "Device that detects or detects any obstacles. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorOBSTACLESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.pH
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta acidez. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta la acidez."
        en: "Device that identifies or detects acidity. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorPHSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Pressão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que sente ou detecta pressão. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o percibe la presión."
        en: "Device that senses or senses pressure. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorPRESSURESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Radiação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que sente ou detecta radiação. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o detecta radiación."
        en: "A device that senses or detects radiation. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorRADIATIONSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Radioatividade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou detecta a decaimento atômico. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que detecta o desintegración atómica."
        en: "A device that senses or detects atomic decay. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorRADIOACTIVITYSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Chuva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou coleta informações relacionadas à chuva. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que percibe o recopila información relacionada con la lluvia."
        en: "A device that perceives or collects information related to rainfall. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorRAINSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Fumaça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta fumaça. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta humo."
        en: "Device that identifies or detects smoke. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorSMOKESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Profundidade.da.Neve
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou mede a profundidade da neve acumulada. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que percibe o mide la profundidad de la nieve acumulada."
        en: "A device that perceives or measures the depth of accumulated snow. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorSNOWDEPTHSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Som
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta som. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que identifica o detecta sonido."
        en: "A device that identifies or detects sound. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorSOUNDSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Temperatura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que identifica ou detecta temperatura. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Dispositivo que identifica o detecta la temperatura."
        en: "Device that identifies or detects temperature. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorTEMPERATURESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Trem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que é colocado na extremidade traseira do último vagão de um trem atuando num equipamento fixo. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que es conectado a la parte trasera del último vagón de un tren que actúa sobre un equipo fijo."
        en: "A device that is placed at the rear end of the last car of a train acting on a fixed equipment. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorTRAINSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Desvio.Ferroviário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que detecta ou detecta a posição de uma lâmina de um AMV. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que detecta o detecta la posición de una cuchilla de un AMV ferroviario."
        en: "A device that detects or detects the position of a blade of an AMV. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorTURNOUTCLOSURESENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Roda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou detecta a passagem de uma roda. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que detecta el paso de una rueda."
        en: "A device that senses or detects the passage of a wheel. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorWHEELSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Sensor.de.Vento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Sensorização
        Niv4: Elemento.Sensor
      Definição:
        pt: "Dispositivo que percebe ou detecta a velocidade e direção do fluxo de ar. Verificar (MQTT) Message Queuing Telemetry Transport."
        es: "Un dispositivo que percibe o detecta la velocidad y la dirección del flujo de aire."
        en: "A device that perceives or senses the speed and direction of airflow. Verify (MQTT) message queuing telemetry transport."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcSensorWINDSENSOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Acessório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Acessório.Avac
      Definição:
        pt: "Acessório do sistema Avac como suportes, ganchos, pedestais, etc."
        es: "Accesorios para sistemas de Avac como soportes, ganchos, pedestales, etc."
        en: "HVAC system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Duto.Conexão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Duto.Avac
      Definição:
        pt: "Conexão de duto é uma junção ou transição no sistema de distribuição de fluxo em dutos."
        es: "La conexión de conductos es una unión o transición en el sistema de distribución de flujo en tuberías."
        en: "Duct connection is a junction or transition in the flow distribution system in pipelines."
      Elementos:
        categoria.revit: "[ OST_DuctFitting ]"
        classe.ifc: "[ IfcDuctFitting ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Duto.Flexível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Duto.Avac
      Definição:
        pt: "Segmentos flexível é um segmentos contínuo não linear do duto que pode ser deformado."
        es: "Los segmentos flexibles son un segmento continuo no lineal del conducto que se puede deformar."
        en: "Flexible segments are a continuous nonlinear segment of the duct that can be deformed."
      Elementos:
        categoria.revit: "[ OST_FlexDuctCurves ]"
        classe.ifc: "[ IfcDuctSegment ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Duto.Segmento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Duto.Avac
      Definição:
        pt: "Segmentos de duto é usado tipicamente para unir duas seções da rede de dutos."
        es: "Los segmentos de conducto se utilizan normalmente para unir dos secciones de la red de conductos."
        en: "Duct segments are typically used to join two sections of the duct network."
      Elementos:
        categoria.revit: "[ OST_DuctCurves ]"
        classe.ifc: "[ IfcDuctSegment ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Duto.Silenciador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Duto.Avac
      Definição:
        pt: "Silenciador de dutos é um dispositivo que geralmente é instalado dentro de sistema de distribuição."
        es: "El silenciador de conducto es un dispositivo que generalmente se instala dentro del sistema de distribución."
        en: "Duct muffler is a device that is usually installed inside distribution system."
      Elementos:
        categoria.revit: "[ OST_DuctInsulations ]"
        classe.ifc: "[ IfcDuctSilencer ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Duto.Silenciador.Conexão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Duto.Avac
      Definição:
        pt: "Tipo de isolador de dutos."
        es: "Tipo aislante de conducto."
        en: "Duct insulator type."
      Elementos:
        categoria.revit: "[ OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSilencer ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Duto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Duto.Avac
      Definição:
        pt: "Duto de AVAC"
        es: "Conducto de AVAC."
        en: "HVAC Duct."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Avac.Compressor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Compressor é um dispositivo que comprime um fluido normalmente utilizado num circuito de refrigeração."
        es: "Un compresor es un dispositivo que comprime un fluido normalmente utilizado en un circuito de refrigeración."
        en: "A compressor is a device that compresses a fluid normally used in a refrigeration circuit."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcCompressor ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Filtro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Filtro é um aparelho utilizado para remover partículas ou matérias gasosas de fluidos e gases."
        es: "Un filtro es un dispositivo que se utiliza para eliminar partículas o materia gaseosa de fluidos y gases."
        en: "A filter is a device used to remove particles or gaseous matter from fluids and gases."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcFilter ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Unitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Os equipamentos unitários normalmente combinam vários componentes num único produto, como alça de ar."
        es: "Los equipos unitarios suelen combinar varios componentes en un solo producto, como una manija de aire."
        en: "Unitary equipment usually combines several components into a single product, such as an air handle."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcUnitaryEquipment ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Bobina.de.Tubos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Feixe de tubos é um dispositivo que consiste em tubos e feixes de tubos usados para transferência de calor e contenção."
        es: "El haz de tubos es un dispositivo que consta de tubos y haces de tubos que se utilizan para la transferencia y contención de calor."
        en: "Bundle of tubes is a device consisting of tubes and bundles of tubes used for heat transfer and containment."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcTubeBundle ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Caldeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Caldeira é um equipamento fechado, classificado para pressão, no qual a água ou outro fluido."
        es: "Una caldera es un equipo cerrado, clasificado para la presión, en el que agua u otro fluido."
        en: "A boiler is a closed piece of equipment, rated for pressure, in which water or other fluid."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Chaminé
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dutos geralmente verticais, utilizados para exaurir gases de equipamentos como caldeiras."
        es: "Generalmente conductos verticales, utilizados para extraer gases de equipos como calderas."
        en: "Generally vertical ducts, used to exhaust gases from equipment such as boilers."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcChimney ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Chiller
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo utilizado para remover calor de um líquido através de um ciclo de refrigeração."
        es: "Dispositivo utilizado para eliminar el calor de un líquido a través de un ciclo de refrigeración."
        en: "A device used to remove heat from a liquid through a refrigeration cycle."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcChiller ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Condensador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo utilizado para dissipar calor, geralmente condensando uma substância."
        es: "Dispositivo que se utiliza para disipar el calor, generalmente mediante la condensación de una sustancia."
        en: "A device used to dissipate heat, usually by condensing a substance."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcCondenser ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Evaporador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo no qual um fluido refrigerante é vaporizado que absorve o calor do fluído."
        es: "Dispositivo en el que se vaporiza un fluido refrigerante que absorbe el calor del fluido."
        en: "A device in which a refrigerant fluid is vaporized that absorbs heat from the fluid."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEvaporator ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Queimador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo que converte combustível em calor através da combustão."
        es: "Un dispositivo que convierte el combustible en calor a través de la combustión."
        en: "A device that converts fuel into heat through combustion."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBurner ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Recuperador.Ar-Ar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo de recuperação de calor ar-ar utiliza um trocador de calor de contracorrente."
        es: "El dispositivo de recuperación de calor aire-aire utiliza un intercambiador de calor a contracorriente."
        en: "Air-to-air heat recovery device uses a countercurrent heat exchanger."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcAirToAirHeatRecovery ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Resfriador.Evaporativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo que esfria o ar saturando-o com vapor de água."
        es: "Un dispositivo que enfría el aire saturándolo con vapor de agua."
        en: "A device that cools the air by saturating it with water vapor."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEvaporativeCooler ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Serpentina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Serpentina é um dispositivo usado para fornecer transferência de calor entre as mídias não misturadas."
        es: "La bobina es un dispositivo que se utiliza para proporcionar transferencia de calor entre los medios no mezclados."
        en: "Coil is a device used to provide heat transfer between the unmixed media."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcCoil ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Torre.Arrefecimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Torre de refrigeração é um dispositivo que rejeita o calor ao ar ambiente, circulando um fluido."
        es: "La torre de enfriamiento es un dispositivo que rechaza el calor en el aire ambiente mediante la circulación de un fluido."
        en: "Cooling tower is a device that rejects heat into ambient air by circulating a fluid."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcCoolingTower ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Trocador.de.Calor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Trocador de calor é um dispositivo usado para fornecer transferência de calor entre meios."
        es: "El intercambiador de calor es un dispositivo que se utiliza para proporcionar transferencia de calor entre medios."
        en: "Heat exchanger is a device used to provide heat transfer between media."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcHeatExchanger ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Umidificador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac
      Definição:
        pt: "Dispositivo que adiciona umidade ao ar."
        es: "Dispositivo que añade humedad al aire."
        en: "Device that adds moisture to the air."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcHumidifier ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Ventilador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac.Uni
      Definição:
        pt: "Ventilador é um dispositivo que transmite trabalho mecânico a um gás."
        es: "Un ventilador es un dispositivo que transmite el trabajo mecánico a un gas."
        en: "A fan is a device that transmits mechanical work to a gas."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcFan ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Aquecedor.de.Ambiente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac.Uni
      Definição:
        pt: "Os aquecedores de ambiente utilizam uma combinação de radiação e/ou convecção natural."
        es: "Los calefactores utilizan una combinación de radiación natural y/o convección."
        en: "Space heaters use a combination of natural radiation and/or convection."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcSpaceHeater ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Aquecedor.Convector
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac.Uni
      Definição:
        pt: "Unidade de distribuição de calor que opera com ar circulado por gravidade."
        es: "Unidad de distribución de calor que funciona con aire circulado por gravedad."
        en: "Heat distribution unit that operates with air circulated by gravity."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcSpaceHeaterCONVECTOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Aquecedor.Radiação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Equipamento.Avac.Uni
      Definição:
        pt: "Unidade de distribuição de calor que opera com radiação térmica."
        es: "Unidad de distribución de calor que funciona con radiación térmica."
        en: "Heat distribution unit that operates with thermal radiation."
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcSpaceHeaterRADIATOR ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Terminal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Terminal.Avac
      Definição:
        pt: "Terminal de duto, pode ser um difusor ou uma boca de retorno."
        es: "Terminal de condutos puede ser un difusor o una boca de retorno."
        en: "Duct terminal, it can be a diffuser or a return mouth."
      Elementos:
        categoria.revit: "[ OST_DuctTerminal ]"
        classe.ifc: "[ IfcAirTerminal ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Caixa.Junção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Terminal.Avac
      Definição:
        pt: "Caixa de junção é um compartimento onde dutos estão conectados."
        es: "La caja de conexiones es un compartimento donde se conectan los conductos."
        en: "Junction box is a compartment where ducts are connected."
      Elementos:
        categoria.revit: "[ OST_DuctFitting ]"
        classe.ifc: "[ IfcJunctionBox ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Caixa.Terminal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Terminal.Avac
      Definição:
        pt: "Caixa terminal de ar normalmente faz parte de sistema de distribuição de dutos de AVAC."
        es: "La caja de terminales de aire suele ser parte del sistema de distribución de conductos de AVAC.."
        en: "Air terminal box is usually part of HVAC duct distribution system."
      Elementos:
        categoria.revit: "[ OST_DuctFitting ]"
        classe.ifc: "[ IfcAirTerminalBox ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Tubo.Conexão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Tubulação.Avac
      Definição:
        pt: "Conexão de tubulação é uma junção ou transição no sistema de distribuição de fluxo de tubulação."
        es: "La conexión de tubería es una unión o transición en el sistema de distribución de flujo de tubería."
        en: "Pipe connection is a junction or transition in the pipe flow distribution system."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Tubo.Segmento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Tubulação.Avac
      Definição:
        pt: "Segmentos de tubo é usado para normalmente juntar duas seções de uma rede de canalização."
        es: "Los segmentos de tubería se utilizan normalmente para unir dos secciones de una red de plomería."
        en: "Pipe segments is used to typically join two sections of a plumbing network."
      Elementos:
        categoria.revit: "[ OST_PipeSegments ]"
        classe.ifc: "[ IfcPipeSegment ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Tubo.Válvula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Tubulação.Avac
      Definição:
        pt: "Válvula é usada em sistema de distribuição de canalização para serviços de construção."
        es: "La válvula se utiliza en el sistema de distribución de plomería para servicios de construcción."
        en: "Valve is used in plumbing distribution system for construction services."
      Elementos:
        categoria.revit: "[ OST_PipeFitting ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E ]"

    - Classe: Avac.Tubulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Avac
        Niv4: Elemento.Tubulação.Avac
      Definição:
        pt: "Cisterna Inferior"
        es: "Cisterna Inferior"
        en: "Lower Cistern."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Acessório.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Gás
        Niv4: Elemento.Acessório.Gás
      Definição:
        pt: "Acessório do sistema Avac como suportes, ganchos, pedestais, etc."
        es: "Accesorios para sistemas de Avac como soportes, ganchos, pedestales, etc."
        en: "HVAC system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"

    - Classe: Terminal.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Gás
        Niv4: Elemento.Terminal.Gás
      Definição:
        pt: "Acessório do sistema Avac como suportes, ganchos, pedestais, etc."
        es: "Accesorios para sistemas de Avac como soportes, ganchos, pedestales, etc."
        en: "HVAC system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"

    - Classe: Tubulação.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Gás
        Niv4: Elemento.Tubulação.Gás
      Definição:
        pt: "Cisterna Inferior"
        es: "Cisterna Inferior"
        en: "Lower Cistern."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Válvula.Gás
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Gás
        Niv4: Elemento.Válvula.Gás
      Definição:
        pt: "Válvula"
        es: "Válvula"
        en: "Valve"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Ventilação.Esgoto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Coletor.Esgoto
      Definição:
        pt: "Ventilação de Esgoto"
        es: "Ventilación de Esgoto"
        en: "Sewer Ventilation"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Coletor.Andar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Coletor.Esgoto
      Definição:
        pt: "Ramal de coleta horizontal do andar "
        es: "Ramal colector horizontal de un piso del edifício"
        en: "Floor Horizontal Collection Branch"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Coletor.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Coletor.Esgoto
      Definição:
        pt: "Ramal de coleta horizonta do prédio"
        es: "Ramal colector horizontal del edificio"
        en: "Horizontal collection branch of the building"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Tubo.de.Queda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Coletor.Esgoto
      Definição:
        pt: "Tubo vertical de queda"
        es: "Tubo colector vertical"
        en: "Downpipe"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Fecho.Hidráulico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Coletor.Esgoto
      Definição:
        pt: "Sifões"
        es: "Sifones"
        en: "Siphons"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Caixa.de.Areia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Visita.Esgoto
      Definição:
        pt: "Caixas de Areia"
        es: "Cajas de arena"
        en: "Sandboxes"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Caixa.de.Inspeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Visita.Esgoto
      Definição:
        pt: "Caixas de Inspeção"
        es: "Cajas de inspección"
        en: "Manholes"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Caixa.Sifonada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Visita.Esgoto
      Definição:
        pt: "Caixas Sifonadas"
        es: "Cajas de sifón"
        en: "Siphon Boxes"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Poço.de.Visita
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Visita.Esgoto
      Definição:
        pt: "Poços de Visita"
        es: "Pozo de visita"
        en: "Manholes"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Acessório.Esgoto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Esgoto
        Niv4: Elemento.Acessório.Esgoto
      Definição:
        pt: "Acessório do sistema de esgoto sanitário como suportes, ganchos, pedestais, etc."
        es: "Accesorio del sistema de desagüe como soportes, ganchos, pedestales, etc."
        en: "Sanitary sewer system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Acessório.Hidraúlico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Acessório.Hidráulico
      Definição:
        pt: "Acessório do sistema de agua como suportes, ganchos, pedestais, etc."
        es: "Accesorios para sistemas de agua como soportes, ganchos, pedestales, etc."
        en: "Water system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Torneira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Torneira"
        es: "Canilla"
        en: "Tap"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Misturador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Misturador"
        es: "Mezclador"
        en: "Mixer"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Chuveiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Chuveiro"
        es: "Ducha"
        en: "Shower"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Ducha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Ducha manual"
        es: "Ducha manual"
        en: "Manual shower"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Medidor.de.Água
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Medidores de Água"
        es: "Medidores de agua"
        en: "Water Meters"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcFlowMeter ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Registro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Registro"
        es: "Registro"
        en: "Registration"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Válvula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Terminal.Hidráulico
      Definição:
        pt: "Válvula"
        es: "Válvula"
        en: "Valve"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Cisterna.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Cisterna Superior"
        es: "Cisterna Superior"
        en: "Upper Cistern"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Cisterna.Intermediária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Cisterna Intermediária"
        es: "Cisterna intermedia"
        en: "Intermediate Cistern"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Cisterna.Inferior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Cisterna Inferior"
        es: "Cisterna Inferior"
        en: "Lower Cistern"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Aquecedor.de.Agua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Aquecedor de água"
        es: "Calefón"
        en: "Water heater"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Boiler
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Boiler"
        es: "Boiler"
        en: "Boiler"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Caldeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Caldeira"
        es: "Caldera"
        en: "Boiler."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcEnergyConversionDevice ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Vaso.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Vaso Sanitário"
        es: "Inodoro"
        en: "Toilet"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Bidet
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Bidet"
        es: "Bidé"
        en: "Bidet"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Pia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Pia Sanitária"
        es: "Bacha Sanitaria"
        en: "Sanitary Sink"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Lavatório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Lavatório"
        es: "Lavabo"
        en: "Washbasin"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Cuba
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Cuba Sanitária"
        es: "Tanque"
        en: "Sanitary Bowl"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Banheira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Equipamento.Hidráulico
      Definição:
        pt: "Banheira"
        es: "Bañera"
        en: "Bathtub"
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Tubulação.Agua
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Tubulação.Hidráulica
      Definição:
        pt: "Tubulação de Água Quente"
        es: "Tubería de agua caliente"
        en: "Hot Water Pipe."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Tubulação.Agua.Reuso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Hidráulicos
        Niv4: Elemento.Tubulação.Hidráulica
      Definição:
        pt: "Tubulação de Água de Reuso"
        es: "Tubería de agua de reuso"
        en: "Reuse Water Pipe."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Acessório.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Acessório.Incêndio
      Definição:
        pt: "Acessório do sistema de agua como suportes, ganchos, pedestais, etc."
        es: "Accesorios para sistemas de agua como soportes, ganchos, pedestales, etc."
        en: "Water system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcFireSuppressionTerminal ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Dispositivo que sinaliza a existência de uma condição ou situação de perigo."
        es: "Dispositivo que señala la existencia de una condición o situación de peligro."
        en: "Device that signals the existence of a condition or situation of danger."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarm ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Campainha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Alarme sonoro."
        es: "Alarma sonora."
        en: "Audible alarm."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmBELL ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Campainha.Caixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Mecanismo de ativação de alarme no qual um vidro de proteção precisa ser quebrado para permitir que o botão seja apertado."
        es: "Mecanismo de activación de alarma en el que es necesario romper un cristal protector para permitir la pulsación del botón."
        en: "Alarm activation mechanism in which a protective glass needs to be broken to allow the button to be pressed."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmBREAKGLASSBUTTON ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Lumínico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Alarme visual luminoso."
        es: "Alarma visual luminosa."
        en: "Visual light alarm."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmLIGHT ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Caixa.Manual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Mecanismo de ativação de alarme no qual a ativação se dá por uma ação de puxamento."
        es: "Mecanismo de activación de alarma en el que la activación se produce mediante una acción de tracción."
        en: "Alarm activation mechanism in which activation occurs by a pulling action."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmMANUALPULLBOX ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Detonador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Dispositivo do tamanho de uma moeda que é usado como um sinal de alerta alto para treinar maquinistas."
        es: "Un dispositivo del tamaño de una moneda que se utiliza como señal de advertencia alta para entrenar a los conductores de trenes."
        en: "A coin-sized device that is used as a high warning signal to train train drivers."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmRAILWAYDETONATOR ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Sirene
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Alarme sonoro produzido por uma sirene."
        es: "Alarma sonora producida por una sirena."
        en: "Audible alarm produced by a siren."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmSIREN ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Alarme.Apito
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Alarme.Incêndio
      Definição:
        pt: "Alarme sonoro produzido por um apito."
        es: "Alarma sonora producida por un silbato."
        en: "Audible alarm produced by a whistle."
      Elementos:
        categoria.revit: "[ OST_FireAlarmDevices ]"
        classe.ifc: "[ IfcAlarmWHISTLE ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Terminal.Combate.Fogo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Terminal de supressão de incêndio tem a finalidade de fornecer um fluido (gás ou líquido) que irá suprimir."
        es: "El terminal de extinción de incendios tiene el propósito de proporcionar un fluido (gas o líquido) que suprimirá."
        en: "Fire suppression terminal has the purpose of providing a fluid (gas or liquid) that will suppress."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminal ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Mangueira.Entrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Conexão de tubulação simétrico que une duas ou mais entradas num único tubo."
        es: "Conexión de tubería simétrica que une dos o más entradas en una sola tubería."
        en: "Symmetrical pipe connection that joins two or more inlets into a single pipe."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalBREECHINGINLET ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Mangueira.Carretel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Estrutura de suporte na qual uma mangueira pode ser enrolada."
        es: "Estructura de soporte en la que se puede enrollar una manguera."
        en: "Support structure on which a hose can be wound."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalHOSEREEL ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Mangueira.Canhão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Monitor de incêndio."
        es: "Monitor de incendios."
        en: "Fire monitor."
      Elementos:
        categoria.revit: "[ OST_SecurityDevices ]"
        classe.ifc: "[ IfcFireSuppressionTerminalFIREMONITOR ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Hidrante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Dispositivo, instalado num tubo, através do qual um suprimento temporário de água pode ser fornecido."
        es: "Un dispositivo, instalado en una tubería, a través del cual se puede suministrar un suministro temporal de agua."
        en: "A device, installed in a pipe, through which a temporary supply of water can be supplied."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalFIREHYDRANT ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sprinkler
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Dispositivo para aspergir água de um cano sob pressão sobre uma área."
        es: "Un dispositivo para rociar agua de una tubería bajo presión sobre un área."
        en: "A device for spraying water from a pipe under pressure over an area."
      Elementos:
        categoria.revit: "[ OST_Sprinklers ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sprinkler.Defletor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Dispositivo conectado a um aspersor para desviar o fluxo de água num padrão de propagação para cobrir o necessário."
        es: "Dispositivo conectado a un aspersor para desviar el flujo de agua en un patrón de propagación para cubrir lo que se necesita."
        en: "Device connected to a sprinkler to divert the flow of water in a propagation pattern to cover what is needed."
      Elementos:
        categoria.revit: "[ OST_Sprinklers ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLERDEFLECTOR ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Detetor.de.Fumaça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Terminal.Incêndio
      Definição:
        pt: "Detetor de fumação."
        es: "Detector de humo."
        en: "Smoke detector."
      Elementos:
        categoria.revit: "[ OST_FireProtection ]"
        classe.ifc: "[ IfcFireSuppressionTerminalFIREHYDRANT ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Reserva.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Tubulação.Incêndio
      Definição:
        pt: "Cisterna Superior"
        es: "Cisterna Superior"
        en: "Upper Cistern."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Reserva.Intermediária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Tubulação.Incêndio
      Definição:
        pt: "Cisterna Intermediária"
        es: "Cisterna intermedia"
        en: "Intermediate Cistern."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Reserva.Inferior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Tubulação.Incêndio
      Definição:
        pt: "Cisterna Inferior"
        es: "Cisterna Inferior"
        en: "Lower Cistern."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Tubulação.Sprinklers
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Tubulação.Incêndio
      Definição:
        pt: "Tubulação de Água Fria"
        es: "Tubería de agua fría"
        en: "Cold Water Pipe"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Tubulação.Mangueira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Elementos.Instalações
        Niv3: Elementos.Incêndio
        Niv4: Elemento.Tubulação.Incêndio
      Definição:
        pt: "Tubulação de Água Fria"
        es: "Tubería de agua fría"
        en: "Cold Water Pipe."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Sis.ESG
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Esgotos
        Niv4: Sistema.de.Esgoto
      Definição:
        pt: "Sistema de esgoto predial."
        es: "Sistema de desagües del edificio."
        en: "Building sewer system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDRAINAGE ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Sis.VEN
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Esgotos
        Niv4: Sistema.de.Esgoto
      Definição:
        pt: "Sistema de ventilação do esgoto predial."
        es: "Sistema de ventilación de desagües."
        en: "Building sewer ventilation system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemVENT ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Sis.TOX
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Esgotos
        Niv4: Sistema.de.Esgoto
      Definição:
        pt: "Sistema de esgoto de fluídos tóxicos separados do esgoto normal."
        es: "Sistema de desagües de fluídos tóxicos separados del desagües normal."
        en: "Toxic fluid drain system separated from normal drains."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemVENT ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Sis.GAS
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Doméstico
      Definição:
        pt: "Sistema de Gás Doméstico"
        es: "Sistema de gas doméstico"
        en: "Home Gas System"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Sis.OXI
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Oxigênio para Terapia respiratória, emergências, ventilação"
        es: "Sistema de Oxígeno para Terapias respiratorias, emergencias, ventilación"
        en: "Oxygen System for Respiratory Therapy, Emergencies, Ventilation"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.ARMED
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Ar Medicinal para Anestesia, nebulização, suporte a pacientes sensíveis"
        es: "Sistema de Ar Medicinal para anestesias, nebulizaciones, soporte a pacientes sensibles"
        en: "Medical Air System for Anesthesia, Nebulization, Sensitive Patient Support"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.ACOM
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Ar Comprimido para Ferramentas cirúrgicas, sistemas pneumáticos"
        es: "Sistema de Ar Comprimido para Herramientas cirúrgicas, sistemas pneumáticos"
        en: "Compressed Air System for Surgical Tools, Pneumatic Systems"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemCOMPRESSEDAIR ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.OXINIT
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Óxido Nitroso para Anestesia e analgesia"
        es: "Sistema de Óxido Nitroso para anestesia y analgesia"
        en: "Nitrous Oxide System for Anesthesia and Analgesia"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.NITRO
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Nitrogênio para Criogenia, calibração, acionamento de instrumentos"
        es: "Sistema de Nitrogênio para criogenia, calibración, accionamento de instrumentos"
        en: "Nitrogen System for Cryogenics, Calibration, Instrument Actuation"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.HELIO
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Hélio para Misturas respiratórias e diagnósticos"
        es: "Sistema de Hélio para mezclas respiratorias y diagnósticos"
        en: "Helium System for Respiratory Mixtures and Diagnostics"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemGAS ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.VAC
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Gás
        Niv4: Sistema.de.Gás.Hospitalar
      Definição:
        pt: "Sistema de Vacuo hospitalar"
        es: "Sistema de Vacuo hospitalar"
        en: "Hospital Vacuum System"
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemVACUUM ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Sis.AFR
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Hidráulica
        Niv4: Sistema.de.Hidráulica
      Definição:
        pt: "Sistema de água fria predial."
        es: "Sistema de agua fria del edificio."
        en: "Building cold water system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDOMESTICCOLDWATER ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Sis.AQT
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Hidráulica
        Niv4: Sistema.de.Hidráulica
      Definição:
        pt: "Sistema de água quente predial."
        es: "Sistema de agua caliente del edificio."
        en: "Building hot water system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemDOMESTICHOTWATER ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Sis.PLU
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Sistemas.de.Hidráulica
        Niv4: Sistema.de.Hidráulica
      Definição:
        pt: "Sistema de desagüe pluvial."
        es: "Sistema de desagüe pluvial."
        en: "Rainwater drainage system."
      Elementos:
        categoria.revit: "[ OST_PipingSystem ]"
        classe.ifc: "[ IfcDistributionSystemVENT ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Ace.Esgoto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Esgoto
        Niv4: Peça.de.Esgoto
      Definição:
        pt: "Acessório do sistema de esgotos como suportes, ganchos, pedestais, etc."
        es: "Accesorios del sistema de gas como soportes, ganchos, pedestales, etc."
        en: "Gas system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Esgoto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Esgoto
        Niv4: Peça.de.Esgoto
      Definição:
        pt: "Instalação de Esgoto"
        es: "Instalación de alcantarillado"
        en: "Sewer Installation"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Equ.Ventilação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Esgoto
        Niv4: Peça.de.Esgoto
      Definição:
        pt: "Ventilação de la instalação de desague."
        es: "Ventilación de la instalación del desagüe."
        en: "Ventilation of the drain installation."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Tub.Esgoto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Esgoto
        Niv4: Peça.de.Esgoto
      Definição:
        pt: "Tubulação Sanitária."
        es: "Tuberías higiénicas."
        en: "Sanitary Piping."
      Elementos:
        categoria.revit: "[ OST_PipeSegments : OST_PipeFitting : OST_PipeAccessory ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting : IfcValve : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ace.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Acessório do sistema de gás como suportes, ganchos, pedestais, etc."
        es: "Accesorios del sistema de gas como soportes, ganchos, pedestales, etc."
        en: "Gas system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Queimador
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Queimador de gás."
        es: "Quemador de gas"
        en: "Gas Burner"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBurner ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Registro.de.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Registro de gás."
        es: "Registro de gases"
        en: "Gas Log"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Medidor.de.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Medidores de gás."
        es: "Medidores de gas"
        en: "Gas Meters"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcFlowMeter ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Buchão.de.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Buchão de gás."
        es: "Garrafa de gas"
        en: "Gas Crack"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Cilindro.de.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Cilindro de gás."
        es: "Cilindro de gas"
        en: "Gas Cylinder"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Tanque.de.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Tanque de gás."
        es: "Tanque de gas"
        en: "Gas Tank"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcTank ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Aquecedor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Aquecedor a gás."
        es: "Calefón de gas"
        en: "Gas Heater"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Boiler
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Boiler a gás."
        es: "Termotanque de gas"
        en: "Gas Boiler"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Caldeira
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Caldeira a gás."
        es: "Caldera de gas"
        en: "Gas Industrial Boiler"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEnergyConversionDevice ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Tub.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás
        Niv4: Peça.de.Gás
      Definição:
        pt: "Tubulação de gás."
        es: "Tubería de gas."
        en: "Gas Pipe."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Ace.Gás.Hospitalar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás.Hospitalar
        Niv4: Peça.de.Gás.Hospitalar
      Definição:
        pt: "Acessório do sistema de gás hospitalar como suportes, ganchos, pedestais, etc."
        es: "Accesorios del sistema de gas como soportes, ganchos, pedestales, etc."
        en: "Gas system accessory like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.Hospitalar.Aquecedor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás.Hospitalar
        Niv4: Peça.de.Gás.Hospitalar
      Definição:
        pt: "Aquecedor a gás hospitalar."
        es: "Calefón de gas hospitalar"
        en: "Hospital Gas Heater"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Equ.Hospitalar.Boiler
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás.Hospitalar
        Niv4: Peça.de.Gás.Hospitalar
      Definição:
        pt: "Boiler a gás hospitalar."
        es: "Termotanque de gas hospitalar"
        en: "Hospital Gas Boiler"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcBoiler ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Equ.Hospitalar.Caldeira
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás.Hospitalar
        Niv4: Peça.de.Gás.Hospitalar
      Definição:
        pt: "Caldeira a gás hospitalar."
        es: "Caldera de gas hospitalar"
        en: "Hospital Gas Industrial Boiler"
      Elementos:
        categoria.revit: "[ OST_MechanicalEquipment ]"
        classe.ifc: "[ IfcEnergyConversionDevice ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Tub.Hospitalar.Gás
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Gás.Hospitalar
        Niv4: Peça.de.Gás.Hospitalar
      Definição:
        pt: "Tubulação de gás hospitalar."
        es: "Tubería de gas hospitalar."
        en: "Hospital Gas Pipe."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Ace.Hidráulico
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Acessório do sistema de hidráulica como suportes, ganchos, pedestais, etc."
        es: "Accesorios del sistema de gas hospitalar como soportes, ganchos, pedestales, etc."
        en: "Hospital Gas system accessories like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_PipeAccessory ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Equ.AF
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Instalação de água fria."
        es: "Instalación de agua fría"
        en: "Cold water installation"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Equ.AQ
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Instalação de água caliente."
        es: "Instalación de agua caliente"
        en: "Installation of hot water"
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.38.02 ]"

    - Classe: Equ.Pluvial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Instalação de águas pluviais."
        es: "Instalación de agua de lluvia."
        en: "Rainwater installation."
      Elementos:
        categoria.revit: "[ OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42.04 ]"

    - Classe: Tub.AF
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Tubulação hidráulica de água fria."
        es: "Tubería hidráulica de agua fria."
        en: "Hydraulic Tubing of cold water."
      Elementos:
        categoria.revit: "[ OST_PipeSegments : OST_PipeFitting : OST_PipeAccessory ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting : IfcValve : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tub.AQ
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Tubulação hidráulica de água quente."
        es: "Tubería hidráulica de agua caliente."
        en: "Hydraulic Tubing of hot water."
      Elementos:
        categoria.revit: "[ OST_PipeSegments : OST_PipeFitting : OST_PipeAccessory ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting : IfcValve : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tub.Pluvial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Canalizações
        Niv3: Canalização.de.Hidráulica
        Niv4: Peça.de.Hidráulica
      Definição:
        pt: "Tubulação pluvial."
        es: "Pluvial Pipe."
        en: "Pluvial Pipe."
      Elementos:
        categoria.revit: "[ OST_PipeSegments : OST_PipeFitting : OST_PipeAccessory ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting : IfcValve : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Sis.ARCON
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Sistemas.de.Avac
        Niv4: Sistema.de.Avac
      Definição:
        pt: "Sistema de Gás Doméstico"
        es: "Sistema de gas doméstico"
        en: "Home Gas System"
      Elementos:
        categoria.revit: "[ OST_DuctSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"

    - Classe: Sis.EXA
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Sistemas.de.Avac
        Niv4: Sistema.de.Avac
      Definição:
        pt: "Sistema de Gás Doméstico"
        es: "Sistema de gas doméstico"
        en: "Home Gas System"
      Elementos:
        categoria.revit: "[ OST_DuctSystem ]"
        classe.ifc: "[ IfcDistributionSystem ]"

    - Classe: Ace.Avac
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Dutos.de.Avac
        Niv4: Peça.de.Avac
      Definição:
        pt: "Acessório dos sistemas de Avac como suportes, ganchos, pedestais, etc."
        es: "Accesorios de sistemas HVAC como soportes, ganchos, pedestales, etc."
        en: "Accessory of HVAC systems like brackets, hooks, pedestals, etc."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Equ.Avac
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Dutos.de.Avac
        Niv4: Peça.de.Avac
      Definição:
        pt: "Equipamento de sistema de Avac."
        es: "Equipo del sistema HVAC."
        en: "HVAC system equipment."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Dut.Avac
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Dutos.de.Avac
        Niv4: Peça.de.Avac
      Definição:
        pt: "Dutos de Avac."
        es: "Conductos de climatización."
        en: "HVAC ducts."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Tub.Avac
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Dutos.de.Avac
        Niv4: Peça.de.Avac
      Definição:
        pt: "Tubulação de Avac."
        es: "Tubo de vacío."
        en: "HVAC Tubing."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation : OST_PipeSegments : OST_PipeFitting : OST_PipeAccessory ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory : IfcPipeSegment : IfcPipeFitting : IfcValve ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Ar.Aquecido
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de aquecimento de ar."
        es: "Diseño de instalación de calefacción de aire."
        en: "Air heating installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Resfriado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de resfriamento de ar."
        es: "Diseño de instalación de refrigeración por aire."
        en: "Air cooling installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Insuflado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de resfriamento de ar (Insuflado)."
        es: "Diseño de instalación de refrigeración por aire (Blown)."
        en: "Air cooling installation project (Inflated)."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Retornado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de resfriamento de ar (Retorno)."
        es: "Diseño de instalación de refrigeración por aire (Retorno)."
        en: "Air Cooling Installation Project (Return)."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Exausto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de exaustão mecânica do ar."
        es: "Diseño de instalación mecánica de escape de aire."
        en: "Mechanical exhaust installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Ventilado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de ventilação de ar interno."
        es: "Proyecto de instalación de ventilación interna del aire."
        en: "Indoor air ventilation installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Filtrado.Interno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Interior
      Definição:
        pt: "Projeto de instalação de filtragem de ar interior."
        es: "Proyecto de instalación de filtración de aire interior."
        en: "Indoor air filtration installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Filtrado.Externo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Exterior
      Definição:
        pt: "Projeto de instalação de filtragem de ar externo."
        es: "Proyecto de instalación de filtración de aire exterior."
        en: "Outdoor air filtration installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Ar.Captado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Climatização
        Niv3: Qualidade.de.Ar
        Niv4: Ar.Exterior
      Definição:
        pt: "Projeto de instalação de captação de ar externo."
        es: "Proyecto de instalación de toma de aire externa."
        en: "Outdoor air intake installation project."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"

    - Classe: Sis.INC
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Sistemas.de.Incêndio
        Niv4: Sistema.de.Incêndio
      Definição:
        pt: "Porta corta-fogo que fechada impede a passagem de fogo e fumaça."
        es: "La puerta cortafuegos que se cierra impide el paso del fuego y el humo."
        en: "Fire door that closed prevents the passage of fire and smoke."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Sprinkler.Pendente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Sprinkler Pendente é um chuveiro automático instalado no teto com o jato de água para baixo."
        es: "El colgante de aspersores es una ducha automática instalada en el techo con el chorro de agua hacia abajo."
        en: "Sprinkler Pendant is an automatic shower installed on the ceiling with the water jet down."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Sprinkler.Upright 
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Sprinkler Upright é um chuveiro automático instalado em tubulação exposta abaixo do teto com o jato de água para cima."
        es: "El rociador vertical es una ducha automática instalada en tuberías expuestas bajo el techo con el chorro de agua hacia arriba."
        en: "Upright Sprinkler is an automatic shower installed in exposed piping below the ceiling with the water jet up."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Sprinkler.Lateral
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Sprinkler Lateral é um chuveiro automático instalado em paredes, ideal para corredores."
        es: "El rociador lateral es una ducha automática instalada en las paredes, ideal para pasillos."
        en: "Side Sprinkler is an automatic shower installed on walls, ideal for corridors."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Detector.Iônico
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Detecta partículas muito pequenas de fumaça em incêndios de combustão rápida."
        es: "Detecta partículas muy pequeñas de humo en incendios de combustión rápida."
        en: "Detects very small particles of smoke in fast-burning fires."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Detector.Óptico
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Detecta fumaça por meio da dispersão da luz em uma câmara interna. Mais eficaz em incêndios de combustão lenta (fumaça densa). É o tipo mais comum em edifícios residenciais e comerciais."
        es: "Detecta el humo dispersando la luz en una cámara interna. Más efectivo en incendios latentes (humo denso). Es el tipo más común en edificios residenciales y comerciales."
        en: "It detects smoke by scattering light in an internal chamber. Most effective on smoldering fires (dense smoke). It is the most common type in residential and commercial buildings."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Detector.Aspiração
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Detecta usando uma rede de tubos que aspira continuamente o ar do ambiente. Detecta partículas muito pequenas, permitindo detecção precoce. Ideal para data centers, museus, bibliotecas e ambientes críticos."
        es: "Detecta el uso de una red de tuberías que succiona continuamente aire del entorno. Detecta partículas muy pequeñas, permitiendo una detección temprana. Ideal para centros de datos, museos, bibliotecas y entornos críticos."
        en: "It detects using a network of pipes that continuously sucks in air from the environment. Detects very small particles, allowing early detection. Ideal for data centers, museums, libraries, and critical environments."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Detector.Lineal
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Detecta graças a um feixe de luz (laser ou infravermelho) entre emissor e receptor."
        es: "Detecta gracias a un haz de luz (láser o infrarrojo) entre el emisor y el receptor."
        en: "It detects thanks to a beam of light (laser or infrared) between emitter and receiver."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Equ.Detector.Combinado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Canalização.de.Incêndio
        Niv4: Peças.Combate.de.Incêndio
      Definição:
        pt: "Detector que integra detecção de fumaça e calor no mesmo dispositivo. Aumenta a confiabilidade, sendo indicado para ambientes industriais ou com variações de temperatura."
        es: "Detector que integra detección de humo y calor en el mismo dispositivo. Aumenta la fiabilidad, estando indicado para entornos industriales o con variaciones de temperatura."
        en: "Detector that integrates smoke and heat detection in the same device. Increases reliability, being indicated for industrial environments or with temperature variations."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Corta.Fogo.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Proteções.Passivas
        Niv4: Peças.Passivas.de.Incêndio
      Definição:
        pt: "Porta corta-fogo que fechada impede a passagem de fogo e fumaça."
        es: "La puerta cortafuegos que se cierra impide el paso del fuego y el humo."
        en: "Fire door that closed prevents the passage of fire and smoke."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Corta.Fogo.Alvenaria
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Proteções.Passivas
        Niv4: Peças.Passivas.de.Incêndio
      Definição:
        pt: "Paredes e divisórias que limitam a propagação das chamas graças às suas propriedades de resistência ao fogo, projetadas especificamente para essa função."
        es: "Muros y tabiques que limitan la propagación de las llamas gracias a sus propiedades de resistencia al fuego, diseñados específicamente para esta función."
        en: "Walls and partitions that limit the spread of flames thanks to their fire resistance properties, designed specifically for this function."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Corta.Fogo.Shaft
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Incêndio
        Niv3: Proteções.Passivas
        Niv4: Peças.Passivas.de.Incêndio
      Definição:
        pt: "Shafts e passagens verticais projetados com selagem intumescente, dumpers antifumaça e barreiras corta-fogo em cada pavimento."
        es: "Pozos y pasadizos verticales diseñados con sellado intumescente, volcadores sin humo y barreras cortafuego en cada planta."
        en: "Shafts and vertical passages designed with intumescent sealing, smoke-free dumpers and fire barriers on each floor."
      Elementos:
        categoria.revit: "[ null ]"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Catálogo.Tubulações
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Catalogação
        Niv3: Catálogos.Usados
        Niv4: Catálogos
      Definição:
        pt: "Catálogo de elementos de tubulações."
        es: "Catálogo de elementos de tuberías."
        en: "Catalogue of piping elements."
      Elementos:
        categoria.revit: "[ OST_PipeSegments : OST_PipeFitting : OST_PipeAccessory ]"
        classe.ifc: "[ IfcPipeSegment : IfcPipeFitting : IfcValve : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Catálogo.Dutos
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Catalogação
        Niv3: Catálogos.Usados
        Niv4: Catálogos
      Definição:
        pt: "Catálogo de elementos de dutagem."
        es: "Catálogo de elementos de oleoductos."
        en: "Catalogue of pipeline elements."
      Elementos:
        categoria.revit: "[ OST_DuctCurves : OST_FlexDuctCurves : OST_DuctFitting : OST_DuctInsulations : OST_DuctFittingInsulation ]"
        classe.ifc: "[ IfcDuctSegment : IfcDuctFitting : IfcDuctSilencer : IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Catálogo.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Catalogação
        Niv3: Catálogos.Usados
        Niv4: Catálogos
      Definição:
        pt: "Catálogo de elementos de incêndio."
        es: "Catálogo de elementos de fuego."
        en: "Fire elements catalogue."
      Elementos:
        categoria.revit: "[ OST_Sprinklers : OST_PipingSystem : OST_PipeSegments : OST_PipeFitting : OST_PipeCurves : OST_PipeConnections : OST_PipeFittingInsulation ]"
        classe.ifc: "[ IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 3E.42 ]"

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
        nome: Projeto_A
        classe: Projeto
        Fatos:
          descrição: "Indivíduo principal com a identificação geral do Projeto"

    - Indivíduo:
        nome: Catálogo.SGC
        classe: Catálogo.de.Fabricante
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Catálogo de produtos de tubulações para saneamento básico da Saint Gobain Canalizações usado no projeto"

    - Indivíduo:
        nome: Catálogo.SGC.Seção.Tubos
        classe: Catálogo.de.Fabricante
        Fatos:
          é.pertencente.a: "Catálogo.SGC"
          descrição: "Seção de Tubos do Catálogo de produtos de tubulações para saneamento básico da Saint Gobain Canalizações"

    - Indivíduo:
        nome: Catálogo.SGC.Seção.Válvulas
        classe: Catálogo.de.Fabricante
        Fatos:
          é.pertencente.a: "Catálogo.SGC"
          descrição: "Seção de Válvulas do Catálogo de produtos de tubulações para saneamento básico da Saint Gobain Canalizações"

    - Indivíduo:
        nome: Catálogo.ESG
        classe: Catálogo.Tubulações
        Fatos:
          é.pertencente.a: "Catálogo.SGC"
          descrição: "Cataloga os produtos da SGC utilizados nas tubulações de esgoto do projeto"

    - Indivíduo:
        nome: Projeto_AVA
        classe: Dutos.de.Avac
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Indivíduos dos sistemas de AVAC do projeto"
          tema: "Instalações"

    - Indivíduo:
        nome: Projeto_ESG
        classe: Canalização.de.Esgoto
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Indivíduos dos sistemas de Esgoto do projeto"
          tema: "Instalações"

    - Indivíduo:
        nome: Projeto_GAS
        classe: Canalização.de.Gás
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Indivíduos dos sistemas de Hidráulica do projeto"
          tema: "Instalações"

    - Indivíduo:
        nome: Projeto_HID
        classe: Canalização.de.Hidráulica
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Indivíduos dos sistemas de Esgoto do projeto"
          tema: "Instalações"

    - Indivíduo:
        nome: Projeto_INC
        classe: Canalização.de.Incêndio
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Indivíduos dos sistemas de Incêndio do projeto"
          tema: "Instalações"

    - Indivíduo:
        nome: Sis_AVA_01
        classe: Sistema.de.Avac
        Fatos:
          é.dentro.de: "Projeto_AVA"
          descrição: "Sistema de insuflamento de ar condicionado"
          tema: "Qualidade do ar interno"
          subtema: "Ar condicionado"
          código: "AIN-01"
          categoria.revit: "[ OST_DuctSystem : OST_DuctCurves : OST_DuctFitting : OST_DuctAccessory : OST_DuctTerminal ]"
          classe.ifc: "[ IfcDistributionSystem : IfcDuctSegment : IfcDuctFitting : IfcDiscreteAccessory : IfcDuctSilencer : IfcJunctionBox : IfcAirTerminalBox : IfcAirTerminal ]"
          código.abnt: "[ 3E.50.02.06 ]"

    - Indivíduo:
        nome: Sis_AVA_02
        classe: Sistema.de.Avac
        Fatos:
          é.dentro.de: "Projeto_AVA"
          descrição: "Sistema de retorno de ar condicionado"
          tema: "Qualidade do ar interno"
          subtema: "Ar condicionado"
          código: "ART-01"
          categoria.revit: "[ OST_DuctSystem : OST_DuctCurves : OST_DuctFitting : OST_DuctAccessory : OST_DuctTerminal ]"
          classe.ifc: "[ IfcDistributionSystem : IfcDuctSegment : IfcDuctFitting : IfcDiscreteAccessory : IfcDuctSilencer : IfcJunctionBox : IfcAirTerminalBox : IfcAirTerminal ]"
          código.abnt: "[ 3E.50.02.06 ]"

    - Indivíduo:
        nome: Sis_AVA_03
        classe: Sistema.de.Avac
        Fatos:
          é.dentro.de: "Projeto_AVA"
          descrição: "Sistema de exaustão mecânica"
          tema: "Qualidade do ar interno"
          subtema: "Exaustão mecânica"
          código: "EXA-01"
          categoria.revit: "[ OST_DuctSystem : OST_DuctCurves : OST_DuctFitting : OST_DuctAccessory : OST_DuctTerminal ]"
          classe.ifc: "[ IfcDistributionSystem : IfcDuctSegment : IfcDuctFitting : IfcDiscreteAccessory : IfcDuctSilencer : IfcJunctionBox : IfcAirTerminalBox : IfcAirTerminal ]"
          código.abnt: "[ 3E.30.04.04 ]"

    - Indivíduo:
        nome: Sis_AFR_01
        classe: Sis.AFR
        Fatos:
          é.dentro.de: "Projeto_HID"
          descrição: "Indivíduo que representa um sistema de Hidráulica do projeto"
          descrição: "Sistema de Esgoto da coluna 1 do Predio"
          tema: "Esgotos"
          categoria.revit: "[ OST_PipingSystem ]"

    - Indivíduo:
        nome: Sis_AQT_01
        classe: Sis.AQT
        Fatos:
          é.dentro.de: "Projeto_HID"
          descrição: "Indivíduo que representa um sistema de Hidráulica do projeto"
          descrição: "Sistema de Esgoto da coluna 1 do Predio"
          tema: "Esgotos"
          categoria.revit: "[ OST_PipingSystem ]"

    - Indivíduo:
        nome: Sis_ESG_01
        classe: Sis.ESG
        Fatos:
          é.dentro.de: "Projeto_ESG"
          descrição: "Indivíduo que representa um sistema de Esgoto do projeto"
          descrição: "Sistema de Esgoto da coluna 1 do Predio"
          tema: "Esgotos"
          categoria.revit: "[ OST_PipingSystem ]"

    - Indivíduo:
        nome: Sis_GAS_01
        classe: Sis.GAS
        Fatos:
          é.dentro.de: "Projeto_GAS"
          descrição: "Indivíduo que representa um sistema de Gás doméstico"
          descrição: "Sistema de Gás da coluna 1 do Predio"
          tema: "Esgotos"
          categoria.revit: "[ OST_PipingSystem ]"

    - Indivíduo:
        nome: Sis_INC_01
        classe: Sis.INC
        Fatos:
          é.dentro.de: "Projeto_INC"
          descrição: "Um sistema do Projeto Específico de Incêndio 01"
          descrição: "Sistema de Incêndio 1 do Predio"
          tema: "Esgotos"
          categoria.revit: "[ OST_PipingSystem ]"

    - Indivíduo:
        nome: Sis_INC_02
        classe: Sis.INC
        Fatos:
          é.dentro.de: "Projeto_INC"
          descrição: "Um sistema do Projeto Específico de Incêndio 01"
          descrição: "Sistema de Incêndio 2 do Predio"
          tema: "Esgotos"
          categoria.revit: "[ OST_PipingSystem ]"

    - Indivíduo:
        nome: Dutos.Insuflamento
        classe: Ar.Insuflado
        Fatos:
          é.pertencente.a: "Sis_AVA_01"
          descrição: "Dutos de insuflamento de ar condicionado"
          tema: "Qualidade do ar interno"
          subtema: "Ar condicionado"
          código: "AIN-01"
          categoria.revit: "[ OST_DuctSystem : OST_DuctCurves : OST_DuctFitting : OST_DuctAccessory : OST_DuctTerminal ]"
          classe.ifc: "[ IfcDistributionSystem : IfcDuctSegment : IfcDuctFitting : IfcDiscreteAccessory : IfcDuctSilencer : IfcJunctionBox : IfcAirTerminalBox : IfcAirTerminal ]"
          código.abnt: "[ 3E.50.02.06 ]"

    - Indivíduo:
        nome: Dutos.Retorno
        classe: Ar.Retornado
        Fatos:
          é.pertencente.a: "Sis_AVA_02"
          descrição: "Dutos de retorno de ar condicionado"
          tema: "Qualidade do ar interno"
          subtema: "Ar condicionado"
          código: "ART-01"
          categoria.revit: "[ OST_DuctSystem : OST_DuctCurves : OST_DuctFitting : OST_DuctAccessory : OST_DuctTerminal ]"
          classe.ifc: "[ IfcDistributionSystem : IfcDuctSegment : IfcDuctFitting : IfcDiscreteAccessory : IfcDuctSilencer : IfcJunctionBox : IfcAirTerminalBox : IfcAirTerminal ]"
          código.abnt: "[ 3E.50.02.06 ]"

    - Indivíduo:
        nome: Dutos.Exaustão
        classe: Ar.Exausto
        Fatos:
          é.pertencente.a: "Sis_AVA_03"
          descrição: "Dutos de exaustão mecânica"
          tema: "Qualidade do ar interno"
          subtema: "Exaustão mecânica"
          código: "EXA-01"
          categoria.revit: "[ OST_DuctSystem : OST_DuctCurves : OST_DuctFitting : OST_DuctAccessory : OST_DuctTerminal ]"
          classe.ifc: "[ IfcDistributionSystem : IfcDuctSegment : IfcDuctFitting : IfcDiscreteAccessory : IfcDuctSilencer : IfcJunctionBox : IfcAirTerminalBox : IfcAirTerminal ]"
          código.abnt: "[ 3E.30.04.04 ]"

    - Indivíduo:
        nome: Sis_INC_Ativo_01
        classe: Sis.INC
        Fatos:
          é.pertencente.a: "Sis_INC_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: Sis_INC_Ativo_02
        classe: Sis.INC
        Fatos:
          é.pertencente.a: "Sis_INC_02"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: CxaPa_01
        classe: Caixa.de.Passagem
        Fatos:
          é.pertencente.a: "Sis_ESG_01"
          descrição: "Uma caixa de passagem da Tigre"
          tema: "Esgotos"
          quem.fabricou: "Tigre"
          quem.fabricou: "Tigre"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcWasteTerminal ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: CxaPa_02
        classe: Caixa.de.Passagem
        Fatos:
          é.a.jusante.de: "CxaPa_01"
          descrição: "Uma caixa de passagem da Tigre"
          tema: "Esgotos"
          quem.fabricou: "Tigre"
          quem.fabricou: "Tigre"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcWasteTerminal ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: CxaPa_03
        classe: Caixa.de.Passagem
        Fatos:
          é.a.jusante.de: "CxaPa_02"
          descrição: "Uma caixa de passagem da Tigre"
          tema: "Esgotos"
          quem.fabricou: "Tigre"
          quem.fabricou: "Tigre"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcWasteTerminal ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: CxaPa_04
        classe: Caixa.de.Passagem
        Fatos:
          é.a.jusante.de: "CxaPa_03"
          descrição: "Uma caixa de passagem da Tigre"
          tema: "Esgotos"
          quem.fabricou: "Tigre"
          quem.fabricou: "Tigre"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcWasteTerminal ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: DET_ID_678221
        classe: Equ.Detector.Óptico
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Detector de fumaça do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo para detecção de fumaça"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Betta Sistemas Eletrônicos"
          quem.forneceu: "Betta Sistemas Eletrônicos"
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.20 ]"

    - Indivíduo:
        nome: DET_ID_678342
        classe: Equ.Detector.Óptico
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Detector de fumaça do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo para detecção de fumaça"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Betta Sistemas Eletrônicos"
          quem.forneceu: "Betta Sistemas Eletrônicos"
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.20 ]"

    - Indivíduo:
        nome: Ralo_ID_453908
        classe: Ralo.Sifonado
        Fatos:
          é.pertencente.a: "Sis_ESG_01"
          descrição: "Instância de Ralo sifonado que pertence ao sistema ESG_01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Esgotos"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.42.04 ]"

    - Indivíduo:
        nome: Ralo_ID_453909
        classe: Ralo.Sifonado
        Fatos:
          é.pertencente.a: "Sis_ESG_01"
          descrição: "Instância de Ralo sifonado que pertence ao sistema ESG_01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Esgotos"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.42.04 ]"

    - Indivíduo:
        nome: SPK_ID_453908
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_453909
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678250
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678251
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678252
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678253
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678254
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_01"
          descrição: "Instância de Sprinkler do sistema INC01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678255
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678256
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678257
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678258
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678259
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678260
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: SPK_ID_678261
        classe: Equ.Sprinkler.Pendente
        Fatos:
          é.pertencente.a: "Sis_INC_Ativo_02"
          descrição: "Instância de Sprinkler do sistema INC02 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          descrição: "Sistema Ativo de Extinção de Incêndio"
          tema: "Segurança contra Incêndio"
          quem.fabricou: "Nome da empresa fabricante do produto."
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_FireProtection : OST_Sprinklers : OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcSensorSMOKESENSOR : IfcFireSuppressionTerminalSPRINKLER : IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.62.04 ]"

    - Indivíduo:
        nome: TU.PB.K7.0080
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "80"
          comprimento: "6000"
          diâmetro.da.ponta: "98"
          diâmetro.da.bolsa.interno: "101"
          diâmetro.da.bolsa.externo: "144.1"
          profundidade.da.bolsa: "92.5"
          espessura: "6"
          peso.por.metro: "14.5"
          massa: "87"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0100
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "100"
          comprimento: "6000"
          diâmetro.da.ponta: "118"
          diâmetro.da.bolsa.interno: "121"
          diâmetro.da.bolsa.externo: "166.9"
          profundidade.da.bolsa: "94.5"
          espessura: "6"
          peso.por.metro: "18.1"
          massa: "108.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0150
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "150"
          comprimento: "6000"
          diâmetro.da.ponta: "170"
          diâmetro.da.bolsa.interno: "173"
          diâmetro.da.bolsa.externo: "220.8"
          profundidade.da.bolsa: "100.5"
          espessura: "5.2"
          peso.por.metro: "23.3"
          massa: "139.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0200
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "200"
          comprimento: "6000"
          diâmetro.da.ponta: "222"
          diâmetro.da.bolsa.interno: "225"
          diâmetro.da.bolsa.externo: "275.1"
          profundidade.da.bolsa: "106.5"
          espessura: "5.4"
          peso.por.metro: "31.9"
          massa: "191.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0250
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "250"
          comprimento: "6000"
          diâmetro.da.ponta: "274"
          diâmetro.da.bolsa.interno: "277"
          diâmetro.da.bolsa.externo: "328.6"
          profundidade.da.bolsa: "105.5"
          espessura: "5.5"
          peso.por.metro: "40.3"
          massa: "241.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0300
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "300"
          comprimento: "6000"
          diâmetro.da.ponta: "326"
          diâmetro.da.bolsa.interno: "329"
          diâmetro.da.bolsa.externo: "410"
          profundidade.da.bolsa: "107.5"
          espessura: "5.7"
          peso.por.metro: "49.8"
          massa: "298.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0350
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "350"
          comprimento: "6000"
          diâmetro.da.ponta: "378"
          diâmetro.da.bolsa.interno: "381"
          diâmetro.da.bolsa.externo: "465"
          profundidade.da.bolsa: "110.5"
          espessura: "5.9"
          peso.por.metro: "64.9"
          massa: "389.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0400
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "400"
          comprimento: "6000"
          diâmetro.da.ponta: "429"
          diâmetro.da.bolsa.interno: "432"
          diâmetro.da.bolsa.externo: "517"
          profundidade.da.bolsa: "112.5"
          espessura: "6.3"
          peso.por.metro: "77.9"
          massa: "467.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0450
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "450"
          comprimento: "6000"
          diâmetro.da.ponta: "480"
          diâmetro.da.bolsa.interno: "483"
          diâmetro.da.bolsa.externo: "575"
          profundidade.da.bolsa: "115.5"
          espessura: "6.6"
          peso.por.metro: "91.7"
          massa: "550.2"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0500
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "500"
          comprimento: "6000"
          diâmetro.da.ponta: "532"
          diâmetro.da.bolsa.interno: "535"
          diâmetro.da.bolsa.externo: "630"
          profundidade.da.bolsa: "117.5"
          espessura: "7"
          peso.por.metro: "106.1"
          massa: "636.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0600
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "600"
          comprimento: "6000"
          cordão.de.solda: "135"
          diâmetro.da.ponta: "635"
          diâmetro.da.bolsa.interno: "638"
          diâmetro.da.bolsa.externo: "739"
          profundidade.da.bolsa: "122.5"
          espessura: "7.7"
          peso.por.metro: "137.9"
          massa: "827.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0700
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "700"
          comprimento: "7000"
          cordão.de.solda: "158"
          diâmetro.da.ponta: "738"
          diâmetro.da.bolsa.interno: "741"
          diâmetro.da.bolsa.externo: "863"
          profundidade.da.bolsa: "147.5"
          espessura: "8.4"
          peso.por.metro: "176.5"
          massa: "1235.5"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0800
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "800"
          comprimento: "7000"
          cordão.de.solda: "150"
          diâmetro.da.ponta: "842"
          diâmetro.da.bolsa.interno: "845"
          diâmetro.da.bolsa.externo: "974"
          profundidade.da.bolsa: "147.5"
          espessura: "9.1"
          peso.por.metro: "216.3"
          massa: "1514.1"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.0900
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "900"
          comprimento: "7000"
          cordão.de.solda: "155"
          diâmetro.da.ponta: "945"
          diâmetro.da.bolsa.interno: "948"
          diâmetro.da.bolsa.externo: "1082"
          profundidade.da.bolsa: "147.5"
          espessura: "9.8"
          peso.por.metro: "259.4"
          massa: "1815.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.1000
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "1000"
          comprimento: "7000"
          cordão.de.solda: "165"
          diâmetro.da.ponta: "1048"
          diâmetro.da.bolsa.interno: "1015"
          diâmetro.da.bolsa.externo: "1191"
          profundidade.da.bolsa: "157.5"
          espessura: "10.5"
          peso.por.metro: "316.2"
          massa: "2213.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K7.1200
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K7"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "1200"
          comprimento: "7000"
          cordão.de.solda: "170"
          diâmetro.da.ponta: "1255"
          diâmetro.da.bolsa.interno: "1258"
          diâmetro.da.bolsa.externo: "1412"
          profundidade.da.bolsa: "167.5"
          espessura: "11.9"
          peso.por.metro: "411.9"
          massa: "2883.3"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K7"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0200
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "200"
          comprimento: "6000"
          diâmetro.da.ponta: "222"
          diâmetro.da.bolsa.interno: "225"
          diâmetro.da.bolsa.externo: "275.1"
          profundidade.da.bolsa: "106.5"
          espessura: "6.3"
          peso.por.metro: "36.7"
          massa: "220.2"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0250
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "250"
          comprimento: "6000"
          diâmetro.da.ponta: "274"
          diâmetro.da.bolsa.interno: "277"
          diâmetro.da.bolsa.externo: "328.6"
          profundidade.da.bolsa: "105.5"
          espessura: "6.8"
          peso.por.metro: "48"
          massa: "288"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0300
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "300"
          comprimento: "6000"
          cordão.de.solda: "115"
          diâmetro.da.ponta: "326"
          diâmetro.da.bolsa.interno: "329"
          diâmetro.da.bolsa.externo: "410"
          profundidade.da.bolsa: "107.5"
          espessura: "7.2"
          peso.por.metro: "60.4"
          massa: "362.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0350
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "350"
          comprimento: "6000"
          cordão.de.solda: "114"
          diâmetro.da.ponta: "378"
          diâmetro.da.bolsa.interno: "381"
          diâmetro.da.bolsa.externo: "465"
          profundidade.da.bolsa: "110.5"
          espessura: "7.7"
          peso.por.metro: "79.7"
          massa: "478.2"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0400
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "400"
          comprimento: "6000"
          cordão.de.solda: "113"
          diâmetro.da.ponta: "429"
          diâmetro.da.bolsa.interno: "432"
          diâmetro.da.bolsa.externo: "517"
          profundidade.da.bolsa: "112.5"
          espessura: "8.1"
          peso.por.metro: "94.7"
          massa: "568.2"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0450
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "450"
          comprimento: "6000"
          cordão.de.solda: "120"
          diâmetro.da.ponta: "480"
          diâmetro.da.bolsa.interno: "483"
          diâmetro.da.bolsa.externo: "575"
          profundidade.da.bolsa: "115.5"
          espessura: "8.6"
          peso.por.metro: "111.8"
          massa: "670.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0500
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "500"
          comprimento: "6000"
          cordão.de.solda: "125"
          diâmetro.da.ponta: "532"
          diâmetro.da.bolsa.interno: "535"
          diâmetro.da.bolsa.externo: "630"
          profundidade.da.bolsa: "117.5"
          espessura: "9"
          peso.por.metro: "129.3"
          massa: "775.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0600
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "600"
          comprimento: "6000"
          cordão.de.solda: "135"
          diâmetro.da.ponta: "635"
          diâmetro.da.bolsa.interno: "638"
          diâmetro.da.bolsa.externo: "739"
          profundidade.da.bolsa: "122.5"
          espessura: "9.9"
          peso.por.metro: "168.4"
          massa: "1010.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0700
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "700"
          comprimento: "7000"
          cordão.de.solda: "158"
          diâmetro.da.ponta: "738"
          diâmetro.da.bolsa.interno: "741"
          diâmetro.da.bolsa.externo: "863"
          profundidade.da.bolsa: "147.5"
          espessura: "10.8"
          peso.por.metro: "215.1"
          massa: "1505.7"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0800
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "800"
          comprimento: "7000"
          cordão.de.solda: "150"
          diâmetro.da.ponta: "842"
          diâmetro.da.bolsa.interno: "845"
          diâmetro.da.bolsa.externo: "974"
          profundidade.da.bolsa: "147.5"
          espessura: "11.7"
          peso.por.metro: "264.1"
          massa: "1848.7"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.0900
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "900"
          comprimento: "7000"
          cordão.de.solda: "155"
          diâmetro.da.ponta: "945"
          diâmetro.da.bolsa.interno: "948"
          diâmetro.da.bolsa.externo: "1082"
          profundidade.da.bolsa: "147.5"
          espessura: "12.6"
          peso.por.metro: "317.2"
          massa: "2220.4"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.1000
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "1000"
          comprimento: "7000"
          cordão.de.solda: "165"
          diâmetro.da.ponta: "1048"
          diâmetro.da.bolsa.interno: "1015"
          diâmetro.da.bolsa.externo: "1191"
          profundidade.da.bolsa: "157.5"
          espessura: "13.5"
          peso.por.metro: "375"
          massa: "2625"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: TU.PB.K9.1200
        classe: Tubo.Rígido.PB
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Tubos"
          descrição: "Tubo ponta e bolsa para adução e distribuição de água bruta ou tratada, conforme ABNT NBR 7675"
          tema: "Canalizações"
          classe: "K9"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "1200"
          comprimento: "7000"
          cordão.de.solda: "170"
          diâmetro.da.ponta: "1255"
          diâmetro.da.bolsa.interno: "1258"
          diâmetro.da.bolsa.externo: "1412"
          profundidade.da.bolsa: "167.5"
          espessura: "15.3"
          peso.por.metro: "505.3"
          massa: "3537.1"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Tubo Bioon Ponta e Bolsa K9"
          categoria.revit: "[ OST_PipeSegments ]"
          classe.ifc: "[ IfcPipeSegment ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: Tubo_ID_334250
        classe: Tub.AF
        Fatos:
          é.pertencente.a: "Sis_AFR_01"
          descrição: "Instância de Tubulação que pertence ao sistema AF01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334251
        classe: Tub.AF
        Fatos:
          é.pertencente.a: "Sis_AFR_01"
          descrição: "Instância de Tubulação que pertence ao sistema AF01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334252
        classe: Tub.AF
        Fatos:
          é.pertencente.a: "Sis_AFR_01"
          descrição: "Instância de Tubulação que pertence ao sistema AF01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334253
        classe: Tub.AF
        Fatos:
          é.pertencente.a: "Sis_AFR_01"
          descrição: "Instância de Tubulação que pertence ao sistema AF01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334254
        classe: Tub.AF
        Fatos:
          é.pertencente.a: "Sis_AFR_01"
          descrição: "Instância de Tubulação que pertence ao sistema AF01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334255
        classe: Tub.AF
        Fatos:
          é.pertencente.a: "Sis_AFR_01"
          descrição: "Instância de Tubulação que pertence ao sistema AF01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334256
        classe: Tub.AQ
        Fatos:
          é.pertencente.a: "Sis_AQT_01"
          descrição: "Instância de Tubulação que pertence ao sistema AQ01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334257
        classe: Tub.AQ
        Fatos:
          é.pertencente.a: "Sis_AQT_01"
          descrição: "Instância de Tubulação que pertence ao sistema AQ01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334258
        classe: Tub.AQ
        Fatos:
          é.pertencente.a: "Sis_AQT_01"
          descrição: "Instância de Tubulação que pertence ao sistema AQ01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334259
        classe: Tub.AQ
        Fatos:
          é.pertencente.a: "Sis_AQT_01"
          descrição: "Instância de Tubulação que pertence ao sistema AQ01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334260
        classe: Tub.AQ
        Fatos:
          é.pertencente.a: "Sis_AQT_01"
          descrição: "Instância de Tubulação que pertence ao sistema AQ01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tubo_ID_334261
        classe: Tub.AQ
        Fatos:
          é.pertencente.a: "Sis_AQT_01"
          descrição: "Instância de Tubulação que pertence ao sistema AQ01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment : IfcPipeFitting ]"
          código.abnt: "[ 3E.38.02 ]"

    - Indivíduo:
        nome: Tgas_ID_434250
        classe: Tub.Gás
        Fatos:
          é.pertencente.a: "Sis_GAS_01"
          descrição: "Instância de Tubulação que pertence ao sistema de Gás doméstico GAS_01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment , IfcPipeFitting ]"
          código.abnt: "[ 3E.54 ]"

    - Indivíduo:
        nome: Tgas_ID_434251
        classe: Tub.Gás
        Fatos:
          é.pertencente.a: "Sis_GAS_01"
          descrição: "Instância de Tubulação que pertence ao sistema de Gás doméstico GAS_01 pode ser individualizado pelo ID de Revit ou pelo indentificador IfcGlobalId de IFC"
          tema: "Canalizações"
          quem.fabricou: "Tigre"
          quem.forneceu: "Nome da empresa vendedora do produto."
          categoria.revit: "[ OST_PipeSegments : OST_PipeFitting ]"
          classe.ifc: "[ IfcPipeSegment , IfcPipeFitting ]"
          código.abnt: "[ 3E.54 ]"

    - Indivíduo:
        nome: VAL.EURO21.0050.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "50"
          pn: "10"
          largura: "250"
          altura.ao.eixo: "222"
          altura: "335"
          diâmetro: "165"
          largura.do.corpo: "95"
          profundidade.do.corpo: "144"
          espessura.do.flange: "19"
          voltas.do.fecho: "12.5"
          massa: "12"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0050.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "50"
          pn: "16"
          largura: "250"
          altura.ao.eixo: "222"
          altura: "335"
          diâmetro: "165"
          largura.do.corpo: "95"
          profundidade.do.corpo: "144"
          espessura.do.flange: "19"
          voltas.do.fecho: "12.5"
          massa: "12"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0050.25
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "50"
          pn: "25"
          largura: "250"
          altura.ao.eixo: "222"
          altura: "335"
          diâmetro: "165"
          largura.do.corpo: "95"
          profundidade.do.corpo: "144"
          espessura.do.flange: "19"
          voltas.do.fecho: "12.5"
          massa: "12"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0080.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "80"
          pn: "10"
          largura: "280"
          altura.ao.eixo: "275"
          altura: "395"
          diâmetro: "200"
          largura.do.corpo: "105"
          profundidade.do.corpo: "174"
          espessura.do.flange: "19"
          voltas.do.fecho: "17"
          massa: "16.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0080.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "80"
          pn: "16"
          largura: "280"
          altura.ao.eixo: "275"
          altura: "395"
          diâmetro: "200"
          largura.do.corpo: "105"
          profundidade.do.corpo: "174"
          espessura.do.flange: "19"
          voltas.do.fecho: "17"
          massa: "16.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0080.25
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "80"
          pn: "25"
          largura: "280"
          altura.ao.eixo: "275"
          altura: "395"
          diâmetro: "200"
          largura.do.corpo: "105"
          profundidade.do.corpo: "174"
          espessura.do.flange: "19"
          voltas.do.fecho: "17"
          massa: "16.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0100.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "100"
          pn: "10"
          largura: "300"
          altura.ao.eixo: "323"
          altura: "456"
          diâmetro: "225"
          largura.do.corpo: "111"
          profundidade.do.corpo: "194"
          espessura.do.flange: "19"
          voltas.do.fecho: "23"
          massa: "20.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0100.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "100"
          pn: "16"
          largura: "300"
          altura.ao.eixo: "323"
          altura: "456"
          diâmetro: "225"
          largura.do.corpo: "111"
          profundidade.do.corpo: "194"
          espessura.do.flange: "19"
          voltas.do.fecho: "23"
          massa: "20.8"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0100.25
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "100"
          pn: "25"
          largura: "300"
          altura.ao.eixo: "323"
          altura: "461"
          diâmetro: "235"
          largura.do.corpo: "111"
          profundidade.do.corpo: "194"
          espessura.do.flange: "19"
          voltas.do.fecho: "23"
          massa: "21.5"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0150.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "150"
          pn: "10"
          largura: "350"
          altura.ao.eixo: "410"
          altura: "573"
          diâmetro: "285"
          largura.do.corpo: "136"
          profundidade.do.corpo: "257"
          espessura.do.flange: "19"
          voltas.do.fecho: "32"
          massa: "36.3"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0150.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "150"
          pn: "16"
          largura: "350"
          altura.ao.eixo: "410"
          altura: "573"
          diâmetro: "285"
          largura.do.corpo: "136"
          profundidade.do.corpo: "257"
          espessura.do.flange: "19"
          voltas.do.fecho: "32"
          massa: "36.3"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0150.25
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "150"
          pn: "25"
          largura: "350"
          altura.ao.eixo: "410"
          altura: "581"
          diâmetro: "300"
          largura.do.corpo: "136"
          profundidade.do.corpo: "257"
          espessura.do.flange: "20"
          voltas.do.fecho: "32"
          massa: "41"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0200.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "200"
          pn: "10"
          largura: "400"
          altura.ao.eixo: "515"
          altura: "745"
          diâmetro: "340"
          largura.do.corpo: "266"
          profundidade.do.corpo: "382"
          espessura.do.flange: "20"
          voltas.do.fecho: "33"
          massa: "75"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0200.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "200"
          pn: "16"
          largura: "400"
          altura.ao.eixo: "515"
          altura: "745"
          diâmetro: "340"
          largura.do.corpo: "266"
          profundidade.do.corpo: "382"
          espessura.do.flange: "20"
          voltas.do.fecho: "33"
          massa: "75"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0250.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "250"
          pn: "10"
          largura: "450"
          altura.ao.eixo: "595"
          altura: "855"
          diâmetro: "400"
          largura.do.corpo: "285"
          profundidade.do.corpo: "470"
          espessura.do.flange: "22"
          voltas.do.fecho: "41.5"
          massa: "121"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0250.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "250"
          pn: "16"
          largura: "450"
          altura.ao.eixo: "595"
          altura: "855"
          diâmetro: "400"
          largura.do.corpo: "285"
          profundidade.do.corpo: "470"
          espessura.do.flange: "22"
          voltas.do.fecho: "41.5"
          massa: "121"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0300.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "300"
          pn: "10"
          largura: "500"
          altura.ao.eixo: "705"
          altura: "1010"
          diâmetro: "455"
          largura.do.corpo: "305"
          profundidade.do.corpo: "538"
          espessura.do.flange: "24.5"
          voltas.do.fecho: "50"
          massa: "174"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO21.0300.16
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 21 com cunha revestida de borracha, atendendo as pressões nominais 10 e 16 nos DNs 50 a 300 de acordo com padrão construtivo ABNT NBR 14968"
          tema: "Válvulas"
          tipo: "EURO21"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "300"
          pn: "16"
          largura: "500"
          altura.ao.eixo: "705"
          altura: "1010"
          diâmetro: "455"
          largura.do.corpo: "305"
          profundidade.do.corpo: "538"
          espessura.do.flange: "24.5"
          voltas.do.fecho: "50"
          massa: "174"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 21"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO22.0080.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 22 com cunha revestida de borracha, nos DN 80 a 300mm. Atende aos ensaios definidos na norma ABNT NBR 14968."
          tema: "Válvulas"
          tipo: "EURO22"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "80"
          pn: "10"
          largura: "203"
          altura.ao.eixo: "275"
          altura: "395"
          diâmetro: "190"
          largura.do.corpo: "105"
          profundidade.do.corpo: "174"
          espessura.do.flange: "19"
          voltas.do.fecho: "17"
          massa: "18"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 22"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO22.0100.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 22 com cunha revestida de borracha, nos DN 80 a 300mm. Atende aos ensaios definidos na norma ABNT NBR 14968."
          tema: "Válvulas"
          tipo: "EURO22"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "100"
          pn: "10"
          largura: "229"
          altura.ao.eixo: "323"
          altura: "456"
          diâmetro: "228"
          largura.do.corpo: "111"
          profundidade.do.corpo: "194"
          espessura.do.flange: "24"
          voltas.do.fecho: "23"
          massa: "23.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 22"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO22.0150.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 22 com cunha revestida de borracha, nos DN 80 a 300mm. Atende aos ensaios definidos na norma ABNT NBR 14968."
          tema: "Válvulas"
          tipo: "EURO22"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "150"
          pn: "10"
          largura: "267"
          altura.ao.eixo: "410"
          altura: "573"
          diâmetro: "280"
          largura.do.corpo: "136"
          profundidade.do.corpo: "257"
          espessura.do.flange: "25"
          voltas.do.fecho: "32"
          massa: "41.6"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 22"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO22.0200.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 22 com cunha revestida de borracha, nos DN 80 a 300mm. Atende aos ensaios definidos na norma ABNT NBR 14968."
          tema: "Válvulas"
          tipo: "EURO22"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "200"
          pn: "10"
          largura: "292"
          altura.ao.eixo: "515"
          altura: "745"
          diâmetro: "343"
          largura.do.corpo: "266"
          profundidade.do.corpo: "382"
          espessura.do.flange: "20"
          voltas.do.fecho: "33"
          massa: "54.5"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 22"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO22.0250.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 22 com cunha revestida de borracha, nos DN 80 a 300mm. Atende aos ensaios definidos na norma ABNT NBR 14968."
          tema: "Válvulas"
          tipo: "EURO22"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "250"
          pn: "10"
          largura: "330"
          altura.ao.eixo: "595"
          altura: "855"
          diâmetro: "406"
          largura.do.corpo: "285"
          profundidade.do.corpo: "470"
          espessura.do.flange: "22"
          voltas.do.fecho: "41.5"
          massa: "97.7"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 22"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Indivíduo:
        nome: VAL.EURO22.0300.10
        classe: Válvula.Euro20
        Fatos:
          é.pertencente.a: "Catálogo.SGC.Seção.Válvulas"
          descrição: "Válvula de gaveta Euro 22 com cunha revestida de borracha, nos DN 80 a 300mm. Atende aos ensaios definidos na norma ABNT NBR 14968."
          tema: "Válvulas"
          tipo: "EURO22"
          material: "FoFo, Ferro Fundido Dúctil"
          quem.fabricou: "Saint Gobain Canalizações"
          dn: "300"
          pn: "10"
          largura: "356"
          altura.ao.eixo: "705"
          altura: "1010"
          diâmetro: "486"
          largura.do.corpo: "305"
          profundidade.do.corpo: "538"
          espessura.do.flange: "24.5"
          voltas.do.fecho: "50"
          massa: "130"
          quem.fabricou: "Saint Gobain Canalizações"
          produto: "Válvula Euro 22"
          categoria.revit: "[ OST_PipeFitting ]"
          classe.ifc: "[ IfcValve ]"
          código.abnt: "[ 0M.20.20.01.07.03 ]"

---
