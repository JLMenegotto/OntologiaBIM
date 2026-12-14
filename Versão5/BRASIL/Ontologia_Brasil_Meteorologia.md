---
type: Brasil_Meteorologia
título: Arquivo de consulta do tema Brasil_Meteorologia
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 14/12/2026 12:06:03
---
```yaml

Ontologia:
  Informação:
          DataHora: "14/12/2026 11:51:45"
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
          é.continente: "América"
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
        nome: Acre
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Acre é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Alagoas
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Alagoas é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Amapá
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Amapá é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Amazonas
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Amazonas é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Bahia
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Bahia é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Ceará
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Ceará é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Distrito.Federal
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Distrito Federal é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Espírito.Santo
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Espírito Santo é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Goiás
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Goiás é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Maranhão
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Maranhão é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Mato.Grosso
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Mato Grosso é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Mato.Grosso.do.Sul
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Mato Grosso do Sul é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Minas.Gerais
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Minas Gerais é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Pará
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Pará é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Paraíba
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Paraíba é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Paraná
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Paraná é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Pernambuco
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Pernambuco é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Piauí
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Piauí é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Rio.de.Janeiro
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Rio de Janeiro é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Rio.Grande.do.Norte
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Rio Grande do Norte é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Rio.Grande.do.Sul
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Rio Grande do Sul é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Rondônia
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Rondônia é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Roraima
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Roraima é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Santa.Catarina
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Santa Catarina é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: São.Paulo
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "São Paulo é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Sergipe
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Sergipe é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: Tocantins
        classe: Estado
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Tocantins é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "Estado"

    - Indivíduo:
        nome: UFed12
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed12 é o Estado de Acre"
          tema: "Brasil"
          subtema: "UF"
          uf: "AC"
          nuf: "12"
          estado: "Acre"

    - Indivíduo:
        nome: UFed27
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed27 é o Estado de Alagoas"
          tema: "Brasil"
          subtema: "UF"
          uf: "AL"
          nuf: "27"
          estado: "Alagoas"

    - Indivíduo:
        nome: UFed16
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed16 é o Estado de Amapá"
          tema: "Brasil"
          subtema: "UF"
          uf: "AP"
          nuf: "16"
          estado: "Amapá"

    - Indivíduo:
        nome: UFed13
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed13 é o Estado de Amazonas"
          tema: "Brasil"
          subtema: "UF"
          uf: "AM"
          nuf: "13"
          estado: "Amazonas"

    - Indivíduo:
        nome: UFed29
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed29 é o Estado de Bahia"
          tema: "Brasil"
          subtema: "UF"
          uf: "BA"
          nuf: "29"
          estado: "Bahia"

    - Indivíduo:
        nome: UFed23
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed23 é o Estado de Ceará"
          tema: "Brasil"
          subtema: "UF"
          uf: "CE"
          nuf: "23"
          estado: "Ceará"

    - Indivíduo:
        nome: UFed53
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed53 é o Distrito Federal"
          tema: "Brasil"
          subtema: "UF"
          uf: "DF"
          nuf: "53"
          estado: "Distrito Federal"

    - Indivíduo:
        nome: UFed32
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed32 é o Estado de Espírito Santo"
          tema: "Brasil"
          subtema: "UF"
          uf: "ES"
          nuf: "32"
          estado: "Espírito Santo"

    - Indivíduo:
        nome: UFed52
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed52 é o Estado de Goiás"
          tema: "Brasil"
          subtema: "UF"
          uf: "GO"
          nuf: "52"
          estado: "Goiás"

    - Indivíduo:
        nome: UFed21
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed21 é o Estado de Maranhão"
          tema: "Brasil"
          subtema: "UF"
          uf: "MA"
          nuf: "21"
          estado: "Maranhão"

    - Indivíduo:
        nome: UFed51
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed51 é o Estado de Mato Grosso"
          tema: "Brasil"
          subtema: "UF"
          uf: "MT"
          nuf: "51"
          estado: "Mato Grosso"

    - Indivíduo:
        nome: UFed50
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed50 é o Estado de Mato Grosso do Sul"
          tema: "Brasil"
          subtema: "UF"
          uf: "MS"
          nuf: "50"
          estado: "Mato Grosso do Sul"

    - Indivíduo:
        nome: UFed31
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed31 é o Estado de Minas Gerais"
          tema: "Brasil"
          subtema: "UF"
          uf: "MG"
          nuf: "31"
          estado: "Minas Gerais"

    - Indivíduo:
        nome: UFed15
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed15 é o Estado de Pará"
          tema: "Brasil"
          subtema: "UF"
          uf: "PA"
          nuf: "15"
          estado: "Pará"

    - Indivíduo:
        nome: UFed25
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed25 é o Estado de Paraíba"
          tema: "Brasil"
          subtema: "UF"
          uf: "PB"
          nuf: "25"
          estado: "Paraíba"

    - Indivíduo:
        nome: UFed41
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed41 é o Estado de Paraná"
          tema: "Brasil"
          subtema: "UF"
          uf: "PR"
          nuf: "41"
          estado: "Paraná"

    - Indivíduo:
        nome: UFed26
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed26 é o Estado de Pernambuco"
          tema: "Brasil"
          subtema: "UF"
          uf: "PE"
          nuf: "26"
          estado: "Pernambuco"

    - Indivíduo:
        nome: UFed22
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed22 é o Estado de Piauí"
          tema: "Brasil"
          subtema: "UF"
          uf: "PI"
          nuf: "22"
          estado: "Piauí"

    - Indivíduo:
        nome: UFed33
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed33 é o Estado de Rio de Janeiro"
          tema: "Brasil"
          subtema: "UF"
          uf: "RJ"
          nuf: "33"
          estado: "Rio de Janeiro"

    - Indivíduo:
        nome: UFed24
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed24 é o Estado de Rio Grande do Norte"
          tema: "Brasil"
          subtema: "UF"
          uf: "RN"
          nuf: "24"
          estado: "Rio Grande do Norte"

    - Indivíduo:
        nome: UFed43
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed43 é o Estado de Rio Grande do Sul"
          tema: "Brasil"
          subtema: "UF"
          uf: "RS"
          nuf: "43"
          estado: "Rio Grande do Sul"

    - Indivíduo:
        nome: UFed11
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed11 é o Estado de Rondônia"
          tema: "Brasil"
          subtema: "UF"
          uf: "RO"
          nuf: "11"
          estado: "Rondônia"

    - Indivíduo:
        nome: UFed14
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed14 é o Estado de Roraima"
          tema: "Brasil"
          subtema: "UF"
          uf: "RR"
          nuf: "14"
          estado: "Roraima"

    - Indivíduo:
        nome: UFed42
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed42 é o Estado de Santa Catarina"
          tema: "Brasil"
          subtema: "UF"
          uf: "SC"
          nuf: "42"
          estado: "Santa Catarina"

    - Indivíduo:
        nome: UFed35
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed35 é o Estado de São Paulo"
          tema: "Brasil"
          subtema: "UF"
          uf: "SP"
          nuf: "35"
          estado: "São Paulo"

    - Indivíduo:
        nome: UFed28
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed28 é o Estado de Sergipe"
          tema: "Brasil"
          subtema: "UF"
          uf: "SE"
          nuf: "28"
          estado: "Sergipe"

    - Indivíduo:
        nome: UFed17
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "UFed17 é o Estado de Tocantins"
          tema: "Brasil"
          subtema: "UF"
          uf: "TO"
          nuf: "17"
          estado: "Tocantins"

    - Indivíduo:
        nome: RO
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed11"
          SameAs: "Rondônia"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Rondônia é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "RO"
          nuf: "11"
          estado: "Rondônia"

    - Indivíduo:
        nome: AC
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed12"
          SameAs: "Acre"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Acre é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "AC"
          nuf: "12"
          estado: "Acre"

    - Indivíduo:
        nome: AM
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed13"
          SameAs: "Amazonas"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Amazonas é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "AM"
          nuf: "13"
          estado: "Amazonas"

    - Indivíduo:
        nome: RR
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed14"
          SameAs: "Roraima"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Roraima é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "RR"
          nuf: "14"
          estado: "Roraima"

    - Indivíduo:
        nome: PA
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed15"
          SameAs: "Pará"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Pará é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "PA"
          nuf: "15"
          estado: "Pará"

    - Indivíduo:
        nome: AP
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed16"
          SameAs: "Amapá"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Amapá é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "AP"
          nuf: "16"
          estado: "Amapá"

    - Indivíduo:
        nome: TO
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed17"
          SameAs: "Tocantins"
          é.agrupado.com: "Estados.do.Norte"
          descrição: "Tocantins é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "TO"
          nuf: "17"
          estado: "Tocantins"

    - Indivíduo:
        nome: MA
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed21"
          SameAs: "Maranhão"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Maranhão é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "MA"
          nuf: "21"
          estado: "Maranhão"

    - Indivíduo:
        nome: PI
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed22"
          SameAs: "Piauí"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Piauí é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "PI"
          nuf: "22"
          estado: "Piauí"

    - Indivíduo:
        nome: CE
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed23"
          SameAs: "Ceará"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Ceará é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "CE"
          nuf: "23"
          estado: "Ceará"

    - Indivíduo:
        nome: RN
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed24"
          SameAs: "Rio.Grande.do.Norte"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Rio Grande do Norte é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "RN"
          nuf: "24"
          estado: "Rio Grande do Norte"

    - Indivíduo:
        nome: PB
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed25"
          SameAs: "Paraíba"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Paraíba é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "PB"
          nuf: "25"
          estado: "Paraíba"

    - Indivíduo:
        nome: PE
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed26"
          SameAs: "Pernambuco"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Pernambuco é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "PE"
          nuf: "26"
          estado: "Pernambuco"

    - Indivíduo:
        nome: AL
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed27"
          SameAs: "Alagoas"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Alagoas é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "AL"
          nuf: "27"
          estado: "Alagoas"

    - Indivíduo:
        nome: SE
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed28"
          SameAs: "Sergipe"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Sergipe é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "SE"
          nuf: "28"
          estado: "Sergipe"

    - Indivíduo:
        nome: BA
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed29"
          SameAs: "Bahia"
          é.agrupado.com: "Estados.do.Nordeste"
          descrição: "Bahia é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "BA"
          nuf: "29"
          estado: "Bahia"

    - Indivíduo:
        nome: MG
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed31"
          SameAs: "Minas.Gerais"
          é.agrupado.com: "Estados.do.Sudeste"
          descrição: "Minas Gerais é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "MG"
          nuf: "31"
          estado: "Minas Gerais"

    - Indivíduo:
        nome: ES
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed32"
          SameAs: "Espírito.Santo"
          é.agrupado.com: "Estados.do.Sudeste"
          descrição: "Espírito Santo é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "ES"
          nuf: "32"
          estado: "Espírito Santo"

    - Indivíduo:
        nome: RJ
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed33"
          SameAs: "Rio.de.Janeiro"
          é.agrupado.com: "Estados.do.Sudeste"
          descrição: "Rio de Janeiro é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "RJ"
          nuf: "33"
          estado: "Rio de Janeiro"

    - Indivíduo:
        nome: SP
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed35"
          SameAs: "São.Paulo"
          é.agrupado.com: "Estados.do.Sudeste"
          descrição: "São Paulo é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "SP"
          nuf: "35"
          estado: "São Paulo"

    - Indivíduo:
        nome: PR
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed41"
          SameAs: "Paraná"
          é.agrupado.com: "Estados.do.Sul"
          descrição: "Paraná é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "PR"
          nuf: "41"
          estado: "Paraná"

    - Indivíduo:
        nome: SC
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed42"
          SameAs: "Santa.Catarina"
          é.agrupado.com: "Estados.do.Sul"
          descrição: "Santa Catarina é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "SC"
          nuf: "42"
          estado: "Santa Catarina"

    - Indivíduo:
        nome: RS
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed43"
          SameAs: "Rio.Grande.do.Sul"
          é.agrupado.com: "Estados.do.Sul"
          descrição: "Rio Grande do Sul é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "RS"
          nuf: "43"
          estado: "Rio Grande do Sul"

    - Indivíduo:
        nome: MS
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed50"
          SameAs: "Mato.Grosso.do.Sul"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          descrição: "Mato Grosso do Sul é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "MS"
          nuf: "50"
          estado: "Mato Grosso do Sul"

    - Indivíduo:
        nome: MT
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed51"
          SameAs: "Mato.Grosso"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          descrição: "Mato Grosso é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "MT"
          nuf: "51"
          estado: "Mato Grosso"

    - Indivíduo:
        nome: GO
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed52"
          SameAs: "Goiás"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          descrição: "Goiás é um Estado da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "GO"
          nuf: "52"
          estado: "Goiás"

    - Indivíduo:
        nome: DF
        classe: UF
        Fatos:
          é.dentro.de: "Brasil"
          SameAs: "UFed53"
          SameAs: "Distrito.Federal"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          descrição: "Distrito Federal da República Federativa de Brasil"
          tema: "Brasil"
          subtema: "UF"
          uf: "DF"
          nuf: "53"
          estado: "Distrito Federal"

    - Indivíduo:
        nome: Manaus
        classe: Capital
        Fatos:
          é.dentro.de: "AM"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Amazonas"
          descrição: "É a cidade capital do Estado de Amazonas do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Belém
        classe: Capital
        Fatos:
          é.dentro.de: "PA"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Pará"
          descrição: "É a cidade capital do Estado de Pará do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Rio.Branco
        classe: Capital
        Fatos:
          é.dentro.de: "AC"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Acre"
          descrição: "É a cidade capital do Estado de Acre do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Porto.Velho
        classe: Capital
        Fatos:
          é.dentro.de: "RO"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Rondônia"
          descrição: "É a cidade capital do Estado de Rondônia do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Palmas
        classe: Capital
        Fatos:
          é.dentro.de: "TO"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Tocantins"
          descrição: "É a cidade capital do Estado de Tocantins do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Macapá
        classe: Capital
        Fatos:
          é.dentro.de: "AP"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Amapá"
          descrição: "É a cidade capital do Estado de Amapá do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Boa.Vista
        classe: Capital
        Fatos:
          é.dentro.de: "RR"
          é.dentro.de: "Região.Norte"
          é.agrupado.com: "Estados.do.Norte"
          é.capital.de: "Roraima"
          descrição: "É a cidade capital do Estado de Roraima do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: São.Luís
        classe: Capital
        Fatos:
          é.dentro.de: "MA"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Maranhão"
          descrição: "É a cidade capital do Estado de Maranhão do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Teresina
        classe: Capital
        Fatos:
          é.dentro.de: "PI"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Piauí"
          descrição: "É a cidade capital do Estado de Piauí do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Fortaleza
        classe: Capital
        Fatos:
          é.dentro.de: "CE"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Ceará"
          descrição: "É a cidade capital do Estado de Ceará do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Natal
        classe: Capital
        Fatos:
          é.dentro.de: "RN"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Rio.Grande.do.Norte"
          descrição: "É a cidade capital do Estado de Rio Grande do Norte do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: João.Pessoa
        classe: Capital
        Fatos:
          é.dentro.de: "PB"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Paraíba"
          descrição: "É a cidade capital do Estado de Paraíba do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Recife
        classe: Capital
        Fatos:
          é.dentro.de: "PE"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Pernambuco"
          descrição: "É a cidade capital do Estado de Pernambuco do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Maceió
        classe: Capital
        Fatos:
          é.dentro.de: "AL"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Alagoas"
          descrição: "É a cidade capital do Estado de Alagoas do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Aracaju
        classe: Capital
        Fatos:
          é.dentro.de: "SE"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Sergipe"
          descrição: "É a cidade capital do Estado de Sergipe do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Salvador
        classe: Capital
        Fatos:
          é.dentro.de: "BA"
          é.dentro.de: "Região.Nordeste"
          é.agrupado.com: "Estados.do.Nordeste"
          é.capital.de: "Bahia"
          descrição: "É a cidade capital do Estado de Bahia do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Cuiabá
        classe: Capital
        Fatos:
          é.dentro.de: "MT"
          é.dentro.de: "Região.Centro-Oeste"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          é.capital.de: "Mato.Grosso"
          descrição: "É a cidade capital do Estado de Mato Grosso do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Goiânia
        classe: Capital
        Fatos:
          é.dentro.de: "GO"
          é.dentro.de: "Região.Centro-Oeste"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          é.capital.de: "Goiás"
          descrição: "É a cidade capital do Estado de Goiás do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Campo.Grande
        classe: Capital
        Fatos:
          é.dentro.de: "MS"
          é.dentro.de: "Região.Centro-Oeste"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          é.capital.de: "Mato.Grosso.do.Sul"
          descrição: "É a cidade capital do Estado de Mato Grosso do Sul do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Brasília
        classe: Capital
        Fatos:
          é.dentro.de: "DF"
          é.dentro.de: "Região.Centro-Oeste"
          é.agrupado.com: "Estados.do.Centro-Oeste"
          é.capital.de: "Distrito.Federal"
          descrição: "É a cidade capital do Estado de Distrito Federal do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Curitiba
        classe: Capital
        Fatos:
          é.dentro.de: "PR"
          é.dentro.de: "Região.Sul"
          é.agrupado.com: "Estados.do.Sul"
          é.capital.de: "Paraná"
          descrição: "É a cidade capital do Estado de Paraná do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Florianópolis
        classe: Capital
        Fatos:
          é.dentro.de: "SC"
          é.dentro.de: "Região.Sul"
          é.agrupado.com: "Estados.do.Sul"
          é.capital.de: "Santa.Catarina"
          descrição: "É a cidade capital do Estado de Santa Catarina do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Porto.Alegre
        classe: Capital
        Fatos:
          é.dentro.de: "RS"
          é.dentro.de: "Região.Sul"
          é.agrupado.com: "Estados.do.Sul"
          é.capital.de: "Rio.Grande.do.Sul"
          descrição: "É a cidade capital do Estado de Rio Grande do Sul do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Belo.Horizonte
        classe: Capital
        Fatos:
          é.dentro.de: "MG"
          é.dentro.de: "Região.Sudeste"
          é.agrupado.com: "Estados.do.Sudeste"
          é.capital.de: "Minas.Gerais"
          descrição: "É a cidade capital do Estado de Minas Gerais do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Vitória
        classe: Capital
        Fatos:
          é.dentro.de: "ES"
          é.dentro.de: "Região.Sudeste"
          é.agrupado.com: "Estados.do.Sudeste"
          é.capital.de: "Espírito.Santo"
          descrição: "É a cidade capital do Estado de Espírito Santo do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: São.Paulo.Capital
        classe: Capital
        Fatos:
          é.dentro.de: "SP"
          é.dentro.de: "Região.Sudeste"
          é.agrupado.com: "Estados.do.Sudeste"
          é.capital.de: "São.Paulo"
          descrição: "É a cidade capital do Estado de São Paulo do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Rio.de.Janeiro.Capital
        classe: Capital
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Região.Sudeste"
          é.agrupado.com: "Estados.do.Sudeste"
          é.capital.de: "Rio.de.Janeiro"
          descrição: "É a cidade capital do Estado de Rio de Janeiro do Brasil"
          tema: "Brasil"
          subtema: "Capital"

    - Indivíduo:
        nome: Estados.do.Norte
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Lista de estados do Norte do Brasil"
          tema: "Brasil"
          subtema: "Região"
          lista: "Norte:AM:PA:AC:RO:TO:AP:RR"

    - Indivíduo:
        nome: Estados.do.Nordeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Lista de estados do Nordeste do Brasil"
          tema: "Brasil"
          subtema: "Região"
          lista: "Nordeste:MA:PI:CE:RN:PB:PE:AL:SE:BA"

    - Indivíduo:
        nome: Estados.do.Centro-Oeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Lista de estados do Centro-Oeste do Brasil"
          tema: "Brasil"
          subtema: "Região"
          lista: "Centro-Oeste:MT:GO:MS:DF"

    - Indivíduo:
        nome: Estados.do.Sudeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Lista de estados do Sudeste do Brasil"
          tema: "Brasil"
          subtema: "Região"
          lista: "Sudeste:MG:ES:SP:RJ"

    - Indivíduo:
        nome: Estados.do.Sul
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          descrição: "Lista de estados do Sul do Brasil"
          tema: "Brasil"
          subtema: "Região"
          lista: "Sul:PR:SC:RS"

    - Indivíduo:
        nome: Região.Norte
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          é.agrupador.de: "Estados.do.Norte"
          é.lista: "Estados.do.Norte"
          descrição: "Região Norte do Brasil"
          tema: "Brasil"
          subtema: "Região"

    - Indivíduo:
        nome: Região.Nordeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          é.agrupador.de: "Estados.do.Nordeste"
          é.lista: "Estados.do.Nordeste"
          descrição: "Lista de estados do Nordeste"
          tema: "Brasil"
          subtema: "Região"

    - Indivíduo:
        nome: Região.Centro-Oeste
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          é.agrupador.de: "Estados.do.Centro-Oeste"
          é.lista: "Estados.do.Centro-Oeste"
          descrição: "Região Centro-Oeste do Brasil"
          tema: "Brasil"
          subtema: "Região"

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
        nome: Região.Sul
        classe: Região
        Fatos:
          é.dentro.de: "Brasil"
          é.agrupador.de: "Estados.do.Sul"
          é.lista: "Estados.do.Sul"
          descrição: "Região Su do Brasill"
          tema: "Brasil"
          subtema: "Região"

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
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação densa e prédios altos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.2
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação densa e prédios medianos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.3
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação densa e prédios baixos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.4
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação dispersa com prédios altos e vegetação"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.5
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação dispersa com prédios medianos e vegetação"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.6
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação dispersa com prédios baixos e vegetação"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.7
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação densa de prédios baixos mas de construção leve"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.8
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação dispersa de prédios baixos de grandes superfícies"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.9
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação dispersa em áreas de solos permeáveis"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.10
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Zona urbanizada com ocupação de prédios industriais em funcionamento"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.A
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Areas de cobertura vegetal densa"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.B
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Areas de cobertura vegetal média"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.C
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Areas de cobertura vegetal baixa"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.D
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Areas de cobertura vegetal tipo gramíneas"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.E
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Areas de cobertura de pédras ou asfálticos"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.F
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Areas de solo sem cobertura ou areias"
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: ZCL.G
        classe: Zona.Climática.Local
        Fatos:
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Espelhos de água."
          tema: "Brasil"
          subtema: "Zona.Climática.Local"

    - Indivíduo:
        nome: EMC.82353
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23/04/1927"
          estação.meteorológica: "82353"
          nome: "ALTAMIRA"
          latitude: "-3,21416666"
          longitude: "-52,21305555"
          altitude: "101,51"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83007
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31/05/1966"
          estação.meteorológica: "83007"
          nome: "ALTO DA BOA VISTA"
          latitude: "-22,96583333"
          longitude: "-43,27916666"
          altitude: "366"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82590
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-12-1962"
          estação.meteorológica: "82590"
          nome: "APODI"
          latitude: "-5,62666666"
          longitude: "-37,815"
          altitude: "131.37"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83442
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-09-1918"
          estação.meteorológica: "83442"
          nome: "ARACUAI"
          latitude: "-16,84888888"
          longitude: "-42,06083333"
          altitude: "317.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82659
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-08-1984"
          estação.meteorológica: "82659"
          nome: "ARAGUAINA"
          latitude: "-7,10388888"
          longitude: "-48,20138888"
          altitude: "231.85"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83579
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-09-1916"
          estação.meteorológica: "83579"
          nome: "ARAXA"
          latitude: "-19,60555555"
          longitude: "-46,94972221"
          altitude: "1018.28"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82890
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-01-1973"
          estação.meteorológica: "82890"
          nome: "ARCO VERDE"
          latitude: "-8,4336111"
          longitude: "-37,05527777"
          altitude: "683.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82696
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1928"
          estação.meteorológica: "82696"
          nome: "AREIA"
          latitude: "-6,97555554"
          longitude: "-35,71805554"
          altitude: "571.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83384
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-04-1976"
          estação.meteorológica: "83384"
          nome: "ARINOS"
          latitude: "-15,91527777"
          longitude: "-46,10722222"
          altitude: "523"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83980
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1911"
          estação.meteorológica: "83980"
          nome: "BAGE"
          latitude: "-31,30555555"
          longitude: "-54,11944443"
          altitude: "245.66"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82768
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-08-1976"
          estação.meteorológica: "82768"
          nome: "BALSAS"
          latitude: "-7,52944443"
          longitude: "-46,04638888"
          altitude: "263.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83179
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-03-1925"
          estação.meteorológica: "83179"
          nome: "BARRA"
          latitude: "-11,08472221"
          longitude: "-43,13888888"
          altitude: "407.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83236
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1923"
          estação.meteorológica: "83236"
          nome: "BARREIRAS"
          latitude: "-12,15583333"
          longitude: "-45,00833333"
          altitude: "447.51"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82191
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-10-1923"
          estação.meteorológica: "82191"
          nome: "BELEM"
          latitude: "-1,43583333"
          longitude: "-48,43722221"
          altitude: "7.13"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83587
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-03-1910"
          estação.meteorológica: "83587"
          nome: "BELO HORIZONTE"
          latitude: "-19,93444444"
          longitude: "-43,95222222"
          altitude: "915.47"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82246
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-07-1971"
          estação.meteorológica: "82246"
          nome: "BELTERRA"
          latitude: "-2,64222221"
          longitude: "-54,94388888"
          altitude: "164.3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82024
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RR"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-01-1923"
          estação.meteorológica: "82024"
          nome: "BOA VISTA"
          latitude: "2,82944443"
          longitude: "-60,66194444"
          altitude: "84.18"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83377
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "DF"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-09-1961"
          estação.meteorológica: "83377"
          nome: "BRASILIA"
          latitude: "-15,78972221"
          longitude: "-47,92583332"
          altitude: "1161.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82188
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-08-1970"
          estação.meteorológica: "82188"
          nome: "BREVES"
          latitude: "-1,68027777"
          longitude: "-50,47805554"
          altitude: "9.8"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83589
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-06-1925"
          estação.meteorológica: "83589"
          nome: "C, DO MATO DENTRO"
          latitude: "-19,02027777"
          longitude: "-43,43388888"
          altitude: "663.02"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82263
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-04-1970"
          estação.meteorológica: "82263"
          nome: "CAMETA"
          latitude: "-2,23972221"
          longitude: "-49,49972221"
          altitude: "9.93"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83698
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-06-1911"
          estação.meteorológica: "83698"
          nome: "CAMPOS"
          latitude: "-21,74249999"
          longitude: "-41,33277777"
          altitude: "11.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83270
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-08-1987"
          estação.meteorológica: "83270"
          nome: "CANARANA"
          latitude: "-13,47083332"
          longitude: "-52,2711111"
          altitude: "430"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83639
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-11-1972"
          estação.meteorológica: "83639"
          nome: "CAPARAO"
          latitude: "-20,5261111"
          longitude: "-41,90916666"
          altitude: "836.25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82042
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RR"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-01-1970"
          estação.meteorológica: "82042"
          nome: "CARACARAI"
          latitude: "1,83249999"
          longitude: "-61,12083332"
          altitude: "51.99"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83485
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1980"
          estação.meteorológica: "83485"
          nome: "CARBONITA"
          latitude: "-17,53305554"
          longitude: "-43,01222222"
          altitude: "765.37"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83526
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1912"
          estação.meteorológica: "83526"
          nome: "CATALAO"
          latitude: "-18,17027777"
          longitude: "-47,95805555"
          altitude: "857.98"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83942
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-04-1912"
          estação.meteorológica: "83942"
          nome: "CAXIAS DO SUL"
          latitude: "-29,1961111"
          longitude: "-51,18638888"
          altitude: "750.16"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82596
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-05-1967"
          estação.meteorológica: "82596"
          nome: "CEARA MIRIM"
          latitude: "-5,65333333"
          longitude: "-35,42583332"
          altitude: "62.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82382
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-08-1976"
          estação.meteorológica: "82382"
          nome: "CHAPADINHA"
          latitude: "-3,74277777"
          longitude: "-43,35222222"
          altitude: "104"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83192
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1934"
          estação.meteorológica: "83192"
          nome: "CIPO"
          latitude: "-11,10138888"
          longitude: "-38,52416666"
          altitude: "143.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82326
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-08-1974"
          estação.meteorológica: "82326"
          nome: "CODAJAS"
          latitude: "-3,8411111"
          longitude: "-62,05527777"
          altitude: "30.31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82676
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-05-1976"
          estação.meteorológica: "82676"
          nome: "COLINAS"
          latitude: "-6,03305554"
          longitude: "-44,23333333"
          altitude: "175.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82861
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-03-1920"
          estação.meteorológica: "82861"
          nome: "CONCEICAO DO ARAGUAIA"
          latitude: "-8,25916666"
          longitude: "-49,26388888"
          altitude: "179.02"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83718
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-07-1971"
          estação.meteorológica: "83718"
          nome: "CORDEIRO"
          latitude: "-22,02222221"
          longitude: "-42,36444444"
          altitude: "505.9"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83286
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-08-1975"
          estação.meteorológica: "83286"
          nome: "CORRENTINA"
          latitude: "-13,33249999"
          longitude: "-44,61749999"
          altitude: "551.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83222
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1957"
          estação.meteorológica: "83222"
          nome: "CRUZ DAS ALMAS"
          latitude: "-12,67527777"
          longitude: "-39,08972221"
          altitude: "219.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83361
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1910"
          estação.meteorológica: "83361"
          nome: "CUIABA"
          latitude: "-15,61999999"
          longitude: "-56,10888888"
          altitude: "157.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83309
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1931"
          estação.meteorológica: "83309"
          nome: "DIAMANTINO"
          latitude: "-14,40611111"
          longitude: "-56,44694444"
          altitude: "274.02"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82610
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1927"
          estação.meteorológica: "82610"
          nome: "EIRUNEPE"
          latitude: "-6,66166666"
          longitude: "-69,86777777"
          altitude: "123.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82678
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-01-1968"
          estação.meteorológica: "82678"
          nome: "FLORIANO"
          latitude: "-6,76166666"
          longitude: "-43,00333333"
          altitude: "126.6"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82212
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1924"
          estação.meteorológica: "82212"
          nome: "FONTE BOA"
          latitude: "-2,51583333"
          longitude: "-66,10083333"
          altitude: "59.34"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83379
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1924"
          estação.meteorológica: "83379"
          nome: "FORMOSA"
          latitude: "-15,54916666"
          longitude: "-47,33888888"
          altitude: "938.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83334
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-04-1976"
          estação.meteorológica: "83334"
          nome: "FORMOSO"
          latitude: "-14,949727"
          longitude: "-46,235795"
          altitude: "854.6"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82397
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-10-1919"
          estação.meteorológica: "82397"
          nome: "FORTALEZA"
          latitude: "-3,81527777"
          longitude: "-38,53777777"
          altitude: "29.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83630
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1910"
          estação.meteorológica: "83630"
          nome: "FRANCA"
          latitude: "-20,58444444"
          longitude: "-47,38249999"
          altitude: "1003.55"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83423
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-1937"
          estação.meteorológica: "83423"
          nome: "GOIANIA"
          latitude: "-16,67305554"
          longitude: "-49,26388888"
          altitude: "748.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83446
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-09-1973"
          estação.meteorológica: "83446"
          nome: "GUARATINGA"
          latitude: "-16,58081"
          longitude: "-39,783182"
          altitude: "197.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83522
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-02-1977"
          estação.meteorológica: "83522"
          nome: "IPAMERI"
          latitude: "-17,72444443"
          longitude: "-48,17194443"
          altitude: "778.14"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83836
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-09-1966"
          estação.meteorológica: "83836"
          nome: "IRATI"
          latitude: "-25,50277777"
          longitude: "-50,63749999"
          altitude: "881.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82445
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1927"
          estação.meteorológica: "82445"
          nome: "ITAITUBA"
          latitude: "-4,27694443"
          longitude: "-55,99305555"
          altitude: "24.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83488
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-03-1925"
          estação.meteorológica: "83488"
          nome: "ITAMARANDIBA"
          latitude: "-17,85972222"
          longitude: "-42,85277777"
          altitude: "919.37"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83695
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1921"
          estação.meteorológica: "83695"
          nome: "ITAPERUNA"
          latitude: "-21,20444444"
          longitude: "-41,90555555"
          altitude: "123.6"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83386
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-06-1912"
          estação.meteorológica: "83386"
          nome: "JANUARIA"
          latitude: "-15,44805555"
          longitude: "-44,36638888"
          altitude: "480"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83464
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-11-1978"
          estação.meteorológica: "83464"
          nome: "JATAI"
          latitude: "-17,9236111"
          longitude: "-51,71749999"
          altitude: "669.84"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82798
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1911"
          estação.meteorológica: "82798"
          nome: "JOAO PESSOA"
          latitude: "-7,09527777"
          longitude: "-34,8486111"
          altitude: "9.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83692
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1909"
          estação.meteorológica: "83692"
          nome: "JUIZ DE FORA"
          latitude: "-21,76999999"
          longitude: "-43,36444444"
          altitude: "936.9"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82723
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-11-1972"
          estação.meteorológica: "82723"
          nome: "LABREA"
          latitude: "-7,26138888"
          longitude: "-64,78999999"
          altitude: "62.23"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83687
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-02-1911"
          estação.meteorológica: "83687"
          nome: "LAVRAS"
          latitude: "-21,2261111"
          longitude: "-44,97972221"
          altitude: "916.19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83242
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-08-1931"
          estação.meteorológica: "83242"
          nome: "LENCOIS"
          latitude: "-12,55777777"
          longitude: "-41,38888888"
          altitude: "438.09"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83766
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-12-1953"
          estação.meteorológica: "83766"
          nome: "LONDRINA"
          latitude: "-23,32555554"
          longitude: "-51,14166666"
          altitude: "566"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82296
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-05-1972"
          estação.meteorológica: "82296"
          nome: "LUZILANDIA(LAG,DO PIAUI)"
          latitude: "-3,46972221"
          longitude: "-42,26805554"
          altitude: "44.13"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82098
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AP"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1924"
          estação.meteorológica: "82098"
          nome: "MACAPA"
          latitude: "-0,04499999"
          longitude: "-51,11"
          altitude: "12.8"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82331
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1909"
          estação.meteorológica: "82331"
          nome: "MANAUS"
          latitude: "-3,10333333"
          longitude: "-60,01638888"
          altitude: "61.25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83767
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-11-1953"
          estação.meteorológica: "83767"
          nome: "MARINGA"
          latitude: "-23,40527777"
          longitude: "-51,93277777"
          altitude: "542"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82181
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-03-1974"
          estação.meteorológica: "82181"
          nome: "MONTE ALEGRE"
          latitude: "-2"
          longitude: "-54,07638888"
          altitude: "100.52"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82792
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-01-1940"
          estação.meteorológica: "82792"
          nome: "MONTEIRO"
          latitude: "-7,89444444"
          longitude: "-37,12472221"
          altitude: "606.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83437
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1911"
          estação.meteorológica: "83437"
          nome: "MONTES CLAROS"
          latitude: "-16,68638888"
          longitude: "-43,84388888"
          altitude: "645.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82588
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-09-1962"
          estação.meteorológica: "82588"
          nome: "MORADA NOVA"
          latitude: "-5,13666666"
          longitude: "-38,35666666"
          altitude: "43.62"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83184
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-01-1913"
          estação.meteorológica: "83184"
          nome: "MORRO DO CHAPEU"
          latitude: "-11,54749999"
          longitude: "-41,15111111"
          altitude: "1001.66"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82598
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1910"
          estação.meteorológica: "82598"
          nome: "NATAL"
          latitude: "-5,83722221"
          longitude: "-35,20777777"
          altitude: "47.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83319
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-08-1987"
          estação.meteorológica: "83319"
          nome: "NOVA XAV,(XAVANTINA)"
          latitude: "-14,69805555"
          longitude: "-52,35027777"
          altitude: "305.33"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82753
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-09-1975"
          estação.meteorológica: "82753"
          nome: "OURICURI"
          latitude: "-7,87944443"
          longitude: "-40,09194444"
          altitude: "462.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83364
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1985"
          estação.meteorológica: "83364"
          nome: "PADRE RICARDO REMETTER"
          latitude: "-15,7761111"
          longitude: "-56,07194443"
          altitude: "207"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83033
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-10-1993"
          estação.meteorológica: "83033"
          nome: "PALMAS"
          latitude: "-10,14777777"
          longitude: "-48,31444444"
          altitude: "267"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82992
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1927"
          estação.meteorológica: "82992"
          nome: "PALMEIRA DOS INDIOS"
          latitude: "-9,42027777"
          longitude: "-36,62027777"
          altitude: "277.98"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83737
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-07-1912"
          estação.meteorológica: "83737"
          nome: "PASSA QUATRO"
          latitude: "-22,38277777"
          longitude: "-44,96694443"
          altitude: "919.55"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83914
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-07-1912"
          estação.meteorológica: "83914"
          nome: "PASSO FUNDO"
          latitude: "-28,2286111"
          longitude: "-52,41194444"
          altitude: "684.05"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82791
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-10-1975"
          estação.meteorológica: "82791"
          nome: "PATOS"
          latitude: "-7,05361111"
          longitude: "-37,27388888"
          altitude: "251.65"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82882
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-09-1975"
          estação.meteorológica: "82882"
          nome: "PAULISTANA"
          latitude: "-8,13222221"
          longitude: "-41,14305555"
          altitude: "376"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83393
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-09-1918"
          estação.meteorológica: "83393"
          nome: "PEDRA AZUL"
          latitude: "-16,00944444"
          longitude: "-41,2811111"
          altitude: "647.97"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82863
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-03-1977"
          estação.meteorológica: "82863"
          nome: "PEDRO AFONSO"
          latitude: "-8,9686111"
          longitude: "-48,17722221"
          altitude: "189.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83228
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-04-1975"
          estação.meteorológica: "83228"
          nome: "PEIXE"
          latitude: "-12,01527777"
          longitude: "-48,54499999"
          altitude: "252.24"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83985
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1925"
          estação.meteorológica: "83985"
          nome: "PELOTAS"
          latitude: "-31,78333333"
          longitude: "-52,41666666"
          altitude: "13"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82983
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1940"
          estação.meteorológica: "82983"
          nome: "PETROLINA"
          latitude: "-9,3886111"
          longitude: "-40,52333332"
          altitude: "372.54"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83376
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-02-1977"
          estação.meteorológica: "83376"
          nome: "PIRENOPOLIS"
          latitude: "-15,85472222"
          longitude: "-48,96611111"
          altitude: "766.92"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83967
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-12-1909"
          estação.meteorológica: "83967"
          nome: "PORTO ALEGRE"
          latitude: "-30,05361111"
          longitude: "-51,17472221"
          altitude: "41.18"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82184
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-04-1928"
          estação.meteorológica: "82184"
          nome: "PORTO DE MOZ"
          latitude: "-1,751055"
          longitude: "-52,236186"
          altitude: "13.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82996
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-03-1927"
          estação.meteorológica: "82996"
          nome: "PORTO DE PEDRAS"
          latitude: "-9,162012"
          longitude: "-35,299881"
          altitude: "42.21"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83064
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1914"
          estação.meteorológica: "83064"
          nome: "PORTO NACIONAL"
          latitude: "-10,71083333"
          longitude: "-48,40638888"
          altitude: "243.28"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83332
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-08-1975"
          estação.meteorológica: "83332"
          nome: "POSSE"
          latitude: "-14,08916666"
          longitude: "-46,36666666"
          altitude: "830.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83097
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-05-1925"
          estação.meteorológica: "83097"
          nome: "PROPRIA"
          latitude: "-10,21388888"
          longitude: "-36,84222221"
          altitude: "18.46"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82586
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1895"
          estação.meteorológica: "82586"
          nome: "QUIXERAMOBIM"
          latitude: "-5,17305554"
          longitude: "-39,28722221"
          altitude: "227.33"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83441
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-03-1925"
          estação.meteorológica: "83441"
          nome: "SALINAS"
          latitude: "-16,154862"
          longitude: "-42,284921"
          altitude: "476.07"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83936
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1911"
          estação.meteorológica: "83936"
          nome: "SANTA MARIA"
          latitude: "-29,72472221"
          longitude: "-53,72055554"
          altitude: "103.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83696
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-12-1921"
          estação.meteorológica: "83696"
          nome: "SANTA MARIA MADALENA"
          latitude: "-21,96805554"
          longitude: "-42,00305555"
          altitude: "640"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83805
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-03-1924"
          estação.meteorológica: "83805"
          nome: "SANTO ANTONIO DE PADUA"
          latitude: "-21,53694444"
          longitude: "-42,16083333"
          altitude: "95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82689
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-10-1938"
          estação.meteorológica: "82689"
          nome: "SAO GONCALO"
          latitude: "-6,83583333"
          longitude: "-38,31166666"
          altitude: "237.04"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83736
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-02-1922"
          estação.meteorológica: "83736"
          nome: "SAO LOURENCO"
          latitude: "-22,12638888"
          longitude: "-45,04333333"
          altitude: "930.65"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83907
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-03-1912"
          estação.meteorológica: "83907"
          nome: "SAO LUIZ GONZAGA"
          latitude: "-28,41722221"
          longitude: "-54,9625"
          altitude: "245.49"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83781
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-11-1945"
          estação.meteorológica: "83781"
          nome: "SAO PAULO(MIR,de SANTANA)"
          latitude: "-23,49638888"
          longitude: "-46,61999999"
          altitude: "785.16"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82690
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-03-1995"
          estação.meteorológica: "82690"
          nome: "SERIDO (CAICO)"
          latitude: "-6,46749999"
          longitude: "-37,08499999"
          altitude: "171.26"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82797
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-09-1929"
          estação.meteorológica: "82797"
          nome: "SURUBIM"
          latitude: "-7,839628"
          longitude: "-35,801056"
          altitude: "421.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83235
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-12-1915"
          estação.meteorológica: "83235"
          nome: "TAGUATINGA"
          latitude: "-12,40222222"
          longitude: "-46,43833333"
          altitude: "604.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82807
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-06-1966"
          estação.meteorológica: "82807"
          nome: "TARAUACA"
          latitude: "-8,16027777"
          longitude: "-70,7686111"
          altitude: "172.27"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82317
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-01-1929"
          estação.meteorológica: "82317"
          nome: "TEFE"
          latitude: "-3,38027777"
          longitude: "-64,72527777"
          altitude: "56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83744
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1912"
          estação.meteorológica: "83744"
          nome: "TERESOPOLIS"
          latitude: "-22,41722221"
          longitude: "-42,97222221"
          altitude: "874.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82145
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-09-1972"
          estação.meteorológica: "82145"
          nome: "TRACUATEUA"
          latitude: "-1,06361111"
          longitude: "-46,86527777"
          altitude: "24.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82198
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-07-1976"
          estação.meteorológica: "82198"
          nome: "TURIACU"
          latitude: "-1,66138888"
          longitude: "-45,37194443"
          altitude: "34.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83428
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-04-1976"
          estação.meteorológica: "83428"
          nome: "UNAI"
          latitude: "-16,36638888"
          longitude: "-46,88944444"
          altitude: "595.59"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.83344
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-12-1935"
          estação.meteorológica: "83344"
          nome: "VITORIA DA CONQUISTA"
          latitude: "-14,88638888"
          longitude: "-40,80138888"
          altitude: "879.47"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMC.82376
        classe: Estação.Meteorológica.Convencional
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica convencional."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-08-1970"
          estação.meteorológica: "82376"
          nome: "ZE DOCA"
          latitude: "-3,26916666"
          longitude: "-45,65111111"
          altitude: "46.71"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A422
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "20-07-2008"
          estação.meteorológica: "A422"
          nome: "ABROLHOS"
          latitude: "-17,96305555"
          longitude: "-38,70333333"
          altitude: "20.93"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A360
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-04-2009"
          estação.meteorológica: "A360"
          nome: "ACARAU"
          latitude: "-3,1211111"
          longitude: "-40,08722221"
          altitude: "67.15"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A657
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-09-2011"
          estação.meteorológica: "A657"
          nome: "AFONSO CLAUDIO"
          latitude: "-20,10416666"
          longitude: "-41,10694444"
          altitude: "507.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A908
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-12-2006"
          estação.meteorológica: "A908"
          nome: "AGUA BOA"
          latitude: "-14,01638888"
          longitude: "-52,21166666"
          altitude: "440"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A756
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-08-2010"
          estação.meteorológica: "A756"
          nome: "AGUA CLARA"
          latitude: "-20,44444444"
          longitude: "-52,87583332"
          altitude: "323.63"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A045
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "DF"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-10-2008"
          estação.meteorológica: "A045"
          nome: "AGUAS EMENDADAS"
          latitude: "-15,59638888"
          longitude: "-47,62583332"
          altitude: "1030.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A549
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-09-2007"
          estação.meteorológica: "A549"
          nome: "AGUAS VERMELHAS"
          latitude: "-15,75166666"
          longitude: "-41,45777777"
          altitude: "754.07"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A534
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "04-08-2007"
          estação.meteorológica: "A534"
          nome: "AIMORES"
          latitude: "-19,53277777"
          longitude: "-41,09083333"
          altitude: "301"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A617
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "24-10-2006"
          estação.meteorológica: "A617"
          nome: "ALEGRE"
          latitude: "-20,75055555"
          longitude: "-41,48888888"
          altitude: "138"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A826
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-09-2006"
          estação.meteorológica: "A826"
          nome: "ALEGRETE"
          latitude: "-29,70916666"
          longitude: "-55,52555554"
          altitude: "120.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A615
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-11-2006"
          estação.meteorológica: "A615"
          nome: "ALFREDO CHAVES"
          latitude: "-20,63638888"
          longitude: "-40,74194444"
          altitude: "14.19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A053
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-03-2016"
          estação.meteorológica: "A053"
          nome: "ALMAS"
          latitude: "-11,28416666"
          longitude: "-47,21222222"
          altitude: "503"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A508
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-12-2002"
          estação.meteorológica: "A508"
          nome: "ALMENARA"
          latitude: "-16,16666666"
          longitude: "-40,68777777"
          altitude: "189.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A924
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "22-05-2007"
          estação.meteorológica: "A924"
          nome: "ALTA FLORESTA"
          latitude: "-10,07722221"
          longitude: "-56,17916666"
          altitude: "291.85"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A253
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-10-2018"
          estação.meteorológica: "A253"
          nome: "ALTAMIRA"
          latitude: "-3,26999999"
          longitude: "-52,39472221"
          altitude: "191"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A909
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-09-2011"
          estação.meteorológica: "A909"
          nome: "ALTO ARAGUAIA"
          latitude: "-17,33944444"
          longitude: "-53,22444443"
          altitude: "753.28"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A024
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "03-06-2007"
          estação.meteorológica: "A024"
          nome: "ALTO PARAISO DE GOIAS"
          latitude: "-14,13305554"
          longitude: "-47,52333332"
          altitude: "1264.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A223
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-06-2008"
          estação.meteorológica: "A223"
          nome: "ALTO PARNAIBA"
          latitude: "-9,10833333"
          longitude: "-45,93194443"
          altitude: "283.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A934
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-01-2008"
          estação.meteorológica: "A934"
          nome: "ALTO TAQUARI"
          latitude: "-17,8411111"
          longitude: "-53,28944444"
          altitude: "862.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A336
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-11-2007"
          estação.meteorológica: "A336"
          nome: "ALVORADA DO GURGUEIA"
          latitude: "-8,37638888"
          longitude: "-43,85944444"
          altitude: "225"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A750
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-06-2008"
          estação.meteorológica: "A750"
          nome: "AMAMBAI"
          latitude: "-23,0025"
          longitude: "-55,32944443"
          altitude: "433.59"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A434
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-2008"
          estação.meteorológica: "A434"
          nome: "AMARGOSA"
          latitude: "-13,00944444"
          longitude: "-39,61694443"
          altitude: "397.8"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A377
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "13-11-2019"
          estação.meteorológica: "A377"
          nome: "ANGICAL DO PIAUI"
          latitude: "-6,08944444"
          longitude: "-42,72749999"
          altitude: "183"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A628
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-08-2017"
          estação.meteorológica: "A628"
          nome: "ANGRA DOS REIS"
          latitude: "-22,97555554"
          longitude: "-44,30333333"
          altitude: "6"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A910
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-10-2006"
          estação.meteorológica: "A910"
          nome: "APIACAS"
          latitude: "-9,56333333"
          longitude: "-57,3936111"
          altitude: "217.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A340
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "13-11-2007"
          estação.meteorológica: "A340"
          nome: "APODI"
          latitude: "-5,62666666"
          longitude: "-37,815"
          altitude: "131.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A113
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "18-07-2008"
          estação.meteorológica: "A113"
          nome: "APUI"
          latitude: "-7,20555555"
          longitude: "-59,8886111"
          altitude: "156.97"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A719
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-10-2006"
          estação.meteorológica: "A719"
          nome: "AQUIDAUANA"
          latitude: "-20,47555554"
          longitude: "-55,78388888"
          altitude: "151.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A409
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-02-2003"
          estação.meteorológica: "A409"
          nome: "ARACAJU"
          latitude: "-10,9525"
          longitude: "-37,05444444"
          altitude: "3.72"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A566
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-05-2017"
          estação.meteorológica: "A566"
          nome: "ARACUAI"
          latitude: "-16,84888888"
          longitude: "-42,03527777"
          altitude: "308"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A013
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-07-2007"
          estação.meteorológica: "A013"
          nome: "ARAGARCAS"
          latitude: "-15,90277777"
          longitude: "-52,24527777"
          altitude: "327.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A054
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-08-2015"
          estação.meteorológica: "A054"
          nome: "ARAGUACU"
          latitude: "-12,59222221"
          longitude: "-49,5286111"
          altitude: "231"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A021
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-01-2007"
          estação.meteorológica: "A021"
          nome: "ARAGUAINA"
          latitude: "-7,10388888"
          longitude: "-48,20111111"
          altitude: "230.76"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A044
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-03-2009"
          estação.meteorológica: "A044"
          nome: "ARAGUATINS"
          latitude: "-5,6436111"
          longitude: "-48,11194444"
          altitude: "130.71"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A353
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-04-2008"
          estação.meteorológica: "A353"
          nome: "ARAPIRACA"
          latitude: "-9,80444444"
          longitude: "-36,61916666"
          altitude: "236.84"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A867
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-09-2008"
          estação.meteorológica: "A867"
          nome: "ARARANGUA"
          latitude: "-28,931353"
          longitude: "-49,49792"
          altitude: "2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A505
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-12-2002"
          estação.meteorológica: "A505"
          nome: "ARAXA"
          latitude: "-19,60583333"
          longitude: "-46,94972221"
          altitude: "1018.32"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A309
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-11-2004"
          estação.meteorológica: "A309"
          nome: "ARCO VERDE"
          latitude: "-8,4336111"
          longitude: "-37,05555555"
          altitude: "683.95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A310
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "15-11-2004"
          estação.meteorológica: "A310"
          nome: "AREIA"
          latitude: "-6,97555554"
          longitude: "-35,71805554"
          altitude: "573.45"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A940
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "17-07-2008"
          estação.meteorológica: "A940"
          nome: "ARIQUEMES"
          latitude: "-9,94888888"
          longitude: "-62,96194444"
          altitude: "128.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A736
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-11-2007"
          estação.meteorológica: "A736"
          nome: "ARIRANHA"
          latitude: "-21,13305554"
          longitude: "-48,84055555"
          altitude: "525.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A606
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-09-2006"
          estação.meteorológica: "A606"
          nome: "ARRAIAL DO CABO"
          latitude: "-22,97527777"
          longitude: "-42,02138888"
          altitude: "5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A120
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-04-2008"
          estação.meteorológica: "A120"
          nome: "AUTAZES"
          latitude: "-3,58333333"
          longitude: "-59,12944443"
          altitude: "19.9"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A725
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-09-2006"
          estação.meteorológica: "A725"
          nome: "AVARE"
          latitude: "-23,10166666"
          longitude: "-48,9411111"
          altitude: "776.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A220
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-07-2008"
          estação.meteorológica: "A220"
          nome: "BACABAL"
          latitude: "-4,24305555"
          longitude: "-44,79499999"
          altitude: "22.33"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A375
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-03-2018"
          estação.meteorológica: "A375"
          nome: "BAIXA GRANDE DO RIBEIRO"
          latitude: "-8,333531"
          longitude: "-45,094625"
          altitude: "519"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A204
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-10-2007"
          estação.meteorológica: "A204"
          nome: "BALSAS"
          latitude: "-7,45555555"
          longitude: "-46,02749999"
          altitude: "271.03"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A565
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-11-2016"
          estação.meteorológica: "A565"
          nome: "BAMBUI"
          latitude: "-20,0311111"
          longitude: "-46,00888888"
          altitude: "697"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A502
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-12-2002"
          estação.meteorológica: "A502"
          nome: "BARBACENA"
          latitude: "-21,22833332"
          longitude: "-43,76777777"
          altitude: "1168.76"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A315
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-05-2007"
          estação.meteorológica: "A315"
          nome: "BARBALHA"
          latitude: "-7,30083333"
          longitude: "-39,2711111"
          altitude: "409.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A128
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-04-2008"
          estação.meteorológica: "A128"
          nome: "BARCELOS"
          latitude: "-0,98722221"
          longitude: "-62,92416666"
          altitude: "29.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A429
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-05-2008"
          estação.meteorológica: "A429"
          nome: "BARRA"
          latitude: "-11,08472221"
          longitude: "-43,13888888"
          altitude: "407.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A741
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-04-2008"
          estação.meteorológica: "A741"
          nome: "BARRA BONITA"
          latitude: "-22,4711111"
          longitude: "-48,5575"
          altitude: "533.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A221
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "05-03-2008"
          estação.meteorológica: "A221"
          nome: "BARRA DO CORDA"
          latitude: "-5,50666666"
          longitude: "-45,23694444"
          altitude: "154.19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A746
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-07-2008"
          estação.meteorológica: "A746"
          nome: "BARRA DO TURVO"
          latitude: "-24,96277777"
          longitude: "-48,41638888"
          altitude: "659.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A402
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-12-2001"
          estação.meteorológica: "A402"
          nome: "BARREIRAS"
          latitude: "-12,12472221"
          longitude: "-45,02694443"
          altitude: "474.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A748
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-06-2010"
          estação.meteorológica: "A748"
          nome: "BARRETOS"
          latitude: "-20,55916666"
          longitude: "-48,54499999"
          altitude: "534.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A755
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-03-2011"
          estação.meteorológica: "A755"
          nome: "BARUERI"
          latitude: "-23,52388888"
          longitude: "-46,86944443"
          altitude: "776.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A759
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-03-2013"
          estação.meteorológica: "A759"
          nome: "BATAGUASSU"
          latitude: "-21,75"
          longitude: "-52,47138888"
          altitude: "392.13"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A705
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-08-2001"
          estação.meteorológica: "A705"
          nome: "BAURU"
          latitude: "-22,35805555"
          longitude: "-49,02888888"
          altitude: "636.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A764
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-10-2016"
          estação.meteorológica: "A764"
          nome: "BEBEDOURO"
          latitude: "-20,94805555"
          longitude: "-48,47138888"
          altitude: "542"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A201
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-01-2003"
          estação.meteorológica: "A201"
          nome: "BELEM"
          latitude: "-1,411228"
          longitude: "-48,439512"
          altitude: "21.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A447
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-07-2009"
          estação.meteorológica: "A447"
          nome: "BELMONTE"
          latitude: "-16,08805555"
          longitude: "-39,21527777"
          altitude: "89.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.F501
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-12-2013"
          estação.meteorológica: "F501"
          nome: "BELO HORIZONTE - CERCADINHO"
          latitude: "-19,97999999"
          longitude: "-43,95861111"
          altitude: "1199.55"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A521
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-10-2006"
          estação.meteorológica: "A521"
          nome: "BELO HORIZONTE - PAMPULHA"
          latitude: "-19,88388888"
          longitude: "-43,96944443"
          altitude: "854.02"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A572
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-08-2025"
          estação.meteorológica: "A572"
          nome: "BELO HORIZONTE - SANTO AGOSTINHO"
          latitude: "-19,93388888"
          longitude: "-43,95222222"
          altitude: "915.47"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A840
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-11-2006"
          estação.meteorológica: "A840"
          nome: "BENTO GONCALVES"
          latitude: "-29,16444444"
          longitude: "-51,53416666"
          altitude: "623.27"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A765
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-01-2017"
          estação.meteorológica: "A765"
          nome: "BERTIOGA"
          latitude: "-23,84472221"
          longitude: "-46,14333333"
          altitude: "5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A135
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-08-2010"
          estação.meteorológica: "A135"
          nome: "BOA VISTA"
          latitude: "2,81694443"
          longitude: "-60,69083333"
          altitude: "82.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A110
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-07-2008"
          estação.meteorológica: "A110"
          nome: "BOCA DO ACRE"
          latitude: "-8,77666666"
          longitude: "-67,33249999"
          altitude: "111.98"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A845
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-06-2007"
          estação.meteorológica: "A845"
          nome: "BOM JARDIM DA SERRA - MORRO DA IGREJA"
          latitude: "-28,12694443"
          longitude: "-49,47972221"
          altitude: "1790.38"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A418
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "17-05-2007"
          estação.meteorológica: "A418"
          nome: "BOM JESUS DA LAPA"
          latitude: "-13,25111111"
          longitude: "-43,40527777"
          altitude: "447.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A326
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-07-2007"
          estação.meteorológica: "A326"
          nome: "BOM JESUS DO PIAUI"
          latitude: "-9,07999999"
          longitude: "-44,32777777"
          altitude: "288"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A226
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-03-2008"
          estação.meteorológica: "A226"
          nome: "BRAGANCA"
          latitude: "-1,05583333"
          longitude: "-46,78277777"
          altitude: "5.6"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A744
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-12-2017"
          estação.meteorológica: "A744"
          nome: "BRAGANCA PAULISTA"
          latitude: "-22,94916666"
          longitude: "-46,5261111"
          altitude: "891"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A001
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "DF"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-05-2000"
          estação.meteorológica: "A001"
          nome: "BRASILIA"
          latitude: "-15,78944444"
          longitude: "-47,92583332"
          altitude: "1160.96"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A927
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-02-2008"
          estação.meteorológica: "A927"
          nome: "BRASNORTE (NOVO MUNDO)"
          latitude: "-12,52194443"
          longitude: "-58,23138888"
          altitude: "426.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A042
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "DF"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-07-2017"
          estação.meteorológica: "A042"
          nome: "BRAZLANDIA"
          latitude: "-15,59972221"
          longitude: "-48,1311111"
          altitude: "1143"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A421
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-07-2008"
          estação.meteorológica: "A421"
          nome: "BREJO GRANDE"
          latitude: "-10,47388888"
          longitude: "-36,48194443"
          altitude: "6.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A228
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-10-2017"
          estação.meteorológica: "A228"
          nome: "BREVES"
          latitude: "-1,68027777"
          longitude: "-50,47805554"
          altitude: "11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A433
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-04-2008"
          estação.meteorológica: "A433"
          nome: "BRUMADO"
          latitude: "-14,18194443"
          longitude: "-41,67222221"
          altitude: "473.37"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A238
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-09-2008"
          estação.meteorológica: "A238"
          nome: "BURITICUPU"
          latitude: "-4,32055554"
          longitude: "-46,44944444"
          altitude: "174.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A432
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "14-05-2008"
          estação.meteorológica: "A432"
          nome: "BURITIRAMA"
          latitude: "-10,72305554"
          longitude: "-43,65111111"
          altitude: "506.06"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A544
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-06-2007"
          estação.meteorológica: "A544"
          nome: "BURITIS"
          latitude: "-15,52416666"
          longitude: "-46,43555555"
          altitude: "894"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A348
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-02-2008"
          estação.meteorológica: "A348"
          nome: "CABACEIRAS"
          latitude: "-7,48333333"
          longitude: "-36,28638888"
          altitude: "391.96"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A329
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-09-2007"
          estação.meteorológica: "A329"
          nome: "CABROBO"
          latitude: "-8,50388888"
          longitude: "-39,31527777"
          altitude: "342.74"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A859
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "18-03-2008"
          estação.meteorológica: "A859"
          nome: "CACADOR"
          latitude: "-26,81916666"
          longitude: "-50,98555555"
          altitude: "944.26"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A769
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-10-2017"
          estação.meteorológica: "A769"
          nome: "CACHOEIRA PAULISTA"
          latitude: "-22,68888888"
          longitude: "-45,00555555"
          altitude: "586"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B808
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-02-2025"
          estação.meteorológica: "B808"
          nome: "CACHOEIRINHA"
          latitude: "-29,95138888"
          longitude: "-51,12416666"
          altitude: "72"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A939
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-07-2008"
          estação.meteorológica: "A939"
          nome: "CACOAL"
          latitude: "-11,44583333"
          longitude: "-61,43416666"
          altitude: "183.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A023
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-05-2007"
          estação.meteorológica: "A023"
          nome: "CAIAPONIA"
          latitude: "-16,96694443"
          longitude: "-51,81749999"
          altitude: "740.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A316
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-01-2007"
          estação.meteorológica: "A316"
          nome: "CAICO"
          latitude: "-6,46749999"
          longitude: "-37,08499999"
          altitude: "171.26"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A344
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-05-2008"
          estação.meteorológica: "A344"
          nome: "CALCANHAR"
          latitude: "-5,16"
          longitude: "-35,48749999"
          altitude: "9.82"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A530
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-11-2006"
          estação.meteorológica: "A530"
          nome: "CALDAS"
          latitude: "-21,91805554"
          longitude: "-46,38305554"
          altitude: "1077.34"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A352
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-05-2008"
          estação.meteorológica: "A352"
          nome: "CAMARATUBA"
          latitude: "-6,56194444"
          longitude: "-35,13527777"
          altitude: "135.51"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A897
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-11-2016"
          estação.meteorológica: "A897"
          nome: "CAMBARA DO SUL"
          latitude: "-29,04916666"
          longitude: "-50,14972221"
          altitude: "1017"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A604
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-11-2002"
          estação.meteorológica: "A604"
          nome: "CAMBUCI"
          latitude: "-21,58749999"
          longitude: "-41,95833333"
          altitude: "46"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A236
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-06-2008"
          estação.meteorológica: "A236"
          nome: "CAMETA"
          latitude: "-2,23972221"
          longitude: "-49,49972221"
          altitude: "9.92"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B803
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-08-2016"
          estação.meteorológica: "B803"
          nome: "CAMPINA DA LAGOA"
          latitude: "-24,57083332"
          longitude: "-52,80027777"
          altitude: "598"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A313
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-12-2006"
          estação.meteorológica: "A313"
          nome: "CAMPINA GRANDE"
          latitude: "-7,22555554"
          longitude: "-35,90472222"
          altitude: "546.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A519
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-07-2006"
          estação.meteorológica: "A519"
          nome: "CAMPINA VERDE"
          latitude: "-19,53916666"
          longitude: "-49,51805554"
          altitude: "559.07"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A884
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-11-2013"
          estação.meteorológica: "A884"
          nome: "CAMPO BOM"
          latitude: "-29,67416666"
          longitude: "-51,06416666"
          altitude: "23.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A702
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-09-2001"
          estação.meteorológica: "A702"
          nome: "CAMPO GRANDE"
          latitude: "-20,44722221"
          longitude: "-54,72249999"
          altitude: "528.47"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A376
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-11-2018"
          estação.meteorológica: "A376"
          nome: "CAMPO MAIOR"
          latitude: "-4,86416666"
          longitude: "-42,14555555"
          altitude: "125"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A905
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "12-12-2002"
          estação.meteorológica: "A905"
          nome: "CAMPO NOVO DOS PARECIS"
          latitude: "-13,78583333"
          longitude: "-57,8386111"
          altitude: "525.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A912
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-11-2006"
          estação.meteorológica: "A912"
          nome: "CAMPO VERDE"
          latitude: "-15,55888888"
          longitude: "-55,17944443"
          altitude: "747"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A706
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-03-2002"
          estação.meteorológica: "A706"
          nome: "CAMPOS DO JORDAO"
          latitude: "-22,75027777"
          longitude: "-45,60388888"
          altitude: "1662.95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A607
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-09-2006"
          estação.meteorológica: "A607"
          nome: "CAMPOS DOS GOYTACAZES"
          latitude: "-21,71472222"
          longitude: "-41,34388888"
          altitude: "17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A620
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-06-2008"
          estação.meteorológica: "A620"
          nome: "CAMPOS DOS GOYTACAZES - SAO TOME"
          latitude: "-22,04166666"
          longitude: "-41,05166666"
          altitude: "7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A043
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "28-10-2012"
          estação.meteorológica: "A043"
          nome: "CAMPOS LINDOS"
          latitude: "-8,15472222"
          longitude: "-46,63944444"
          altitude: "426.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A898
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-02-2019"
          estação.meteorológica: "A898"
          nome: "CAMPOS NOVOS"
          latitude: "-27,3886111"
          longitude: "-51,21583333"
          altitude: "963"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A347
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "06-03-2008"
          estação.meteorológica: "A347"
          nome: "CAMPOS SALES"
          latitude: "-7,07777777"
          longitude: "-40,36277777"
          altitude: "577.95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A879
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "22-08-2008"
          estação.meteorológica: "A879"
          nome: "CANELA"
          latitude: "-29,36888888"
          longitude: "-50,82722221"
          altitude: "830.93"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A811
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-01-2007"
          estação.meteorológica: "A811"
          nome: "CANGUCU"
          latitude: "-31,40333333"
          longitude: "-52,70083333"
          altitude: "446.81"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A365
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "11-06-2010"
          estação.meteorológica: "A365"
          nome: "CANTO DO BURITI"
          latitude: "-8,11805554"
          longitude: "-42,97583332"
          altitude: "312.07"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A887
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-07-2019"
          estação.meteorológica: "A887"
          nome: "CAPAO DO LEAO (PELOTAS)"
          latitude: "-31,8025"
          longitude: "-52,40722222"
          altitude: "13"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A541
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-08-2007"
          estação.meteorológica: "A541"
          nome: "CAPELINHA"
          latitude: "-17,70555555"
          longitude: "-42,38916666"
          altitude: "932.06"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A248
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-04-2011"
          estação.meteorológica: "A248"
          nome: "CAPITAO POCO"
          latitude: "-1,73472221"
          longitude: "-47,0575"
          altitude: "79.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A337
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "09-11-2007"
          estação.meteorológica: "A337"
          nome: "CARACOL"
          latitude: "-9,28583333"
          longitude: "-43,32444443"
          altitude: "515.3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A554
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-05-2007"
          estação.meteorológica: "A554"
          nome: "CARATINGA"
          latitude: "-19,73583333"
          longitude: "-42,13722221"
          altitude: "609.25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A405
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-12-2002"
          estação.meteorológica: "A405"
          nome: "CARAVELAS"
          latitude: "-17,73944444"
          longitude: "-39,25861111"
          altitude: "6.05"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A926
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-04-2008"
          estação.meteorológica: "A926"
          nome: "CARLINDA"
          latitude: "-9,97055554"
          longitude: "-55,82749999"
          altitude: "293.71"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A629
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-10-2018"
          estação.meteorológica: "A629"
          nome: "CARMO"
          latitude: "-21,9386111"
          longitude: "-42,60083333"
          altitude: "293"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A205
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-12-2007"
          estação.meteorológica: "A205"
          nome: "CAROLINA"
          latitude: "-7,33722221"
          longitude: "-47,45972222"
          altitude: "182.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A341
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-11-2007"
          estação.meteorológica: "A341"
          nome: "CARUARU"
          latitude: "-8,36527777"
          longitude: "-36,02833332"
          altitude: "852"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A738
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-06-2007"
          estação.meteorológica: "A738"
          nome: "CASA BRANCA"
          latitude: "-21,78055554"
          longitude: "-47,07527777"
          altitude: "734.15"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A742
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-03-2008"
          estação.meteorológica: "A742"
          nome: "CASSILANDIA"
          latitude: "-19,12249999"
          longitude: "-51,72083332"
          altitude: "494.72"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A202
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-01-2003"
          estação.meteorológica: "A202"
          nome: "CASTANHAL"
          latitude: "-1,30083333"
          longitude: "-47,94805555"
          altitude: "47.13"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A361
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-04-2009"
          estação.meteorológica: "A361"
          nome: "CASTELO DO PIAUI"
          latitude: "-5,34916666"
          longitude: "-41,51222222"
          altitude: "268.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A819
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-07-2006"
          estação.meteorológica: "A819"
          nome: "CASTRO"
          latitude: "-24,77999999"
          longitude: "-50,04638888"
          altitude: "1016"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A034
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-01-2008"
          estação.meteorológica: "A034"
          nome: "CATALAO"
          latitude: "-18,154779"
          longitude: "-47,927614"
          altitude: "900.72"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A237
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-07-2008"
          estação.meteorológica: "A237"
          nome: "CAXIAS"
          latitude: "-4,82138888"
          longitude: "-43,3436111"
          altitude: "84.85"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A548
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-06-2007"
          estação.meteorológica: "A548"
          nome: "CHAPADA GAUCHA"
          latitude: "-15,30027777"
          longitude: "-45,61749999"
          altitude: "873.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A730
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-12-2006"
          estação.meteorológica: "A730"
          nome: "CHAPADAO DO SUL"
          latitude: "-18,80222222"
          longitude: "-52,6025"
          altitude: "820.82"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A206
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-09-2008"
          estação.meteorológica: "A206"
          nome: "CHAPADINHA"
          latitude: "-3,74277777"
          longitude: "-43,35222222"
          altitude: "104"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A895
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-02-2019"
          estação.meteorológica: "A895"
          nome: "CHAPECO"
          latitude: "-27,0853111"
          longitude: "-52,6357111"
          altitude: "679"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B812
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-04-2025"
          estação.meteorológica: "B812"
          nome: "CHARQUEADAS"
          latitude: "-29,96555555"
          longitude: "-51,62555554"
          altitude: "23"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A869
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-03-2008"
          estação.meteorológica: "A869"
          nome: "CIDADE GAUCHA"
          latitude: "-23,35916666"
          longitude: "-52,93194443"
          altitude: "365.79"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A876
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-05-2008"
          estação.meteorológica: "A876"
          nome: "CLEVELANDIA"
          latitude: "-26,41722221"
          longitude: "-52,3486111"
          altitude: "966.06"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A117
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "11-04-2008"
          estação.meteorológica: "A117"
          nome: "COARI"
          latitude: "-4,09749999"
          longitude: "-63,14527777"
          altitude: "33.84"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A222
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-06-2008"
          estação.meteorológica: "A222"
          nome: "COLINAS"
          latitude: "-6,03305554"
          longitude: "-44,23333333"
          altitude: "175.37"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A049
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-11-2016"
          estação.meteorológica: "A049"
          nome: "COLINAS DO TOCANTINS"
          latitude: "-8,09277777"
          longitude: "-48,4786111"
          altitude: "200"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B806
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-05-2016"
          estação.meteorológica: "B806"
          nome: "COLOMBO"
          latitude: "-25,322464"
          longitude: "-49,157733"
          altitude: "950"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A913
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-11-2006"
          estação.meteorológica: "A913"
          nome: "COMODORO"
          latitude: "-13,70805555"
          longitude: "-59,7625"
          altitude: "576.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A520
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-07-2006"
          estação.meteorológica: "A520"
          nome: "CONCEICAO DAS ALAGOAS"
          latitude: "-19,98583333"
          longitude: "-48,15166666"
          altitude: "572.54"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A241
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-09-2008"
          estação.meteorológica: "A241"
          nome: "CONCEICAO DO ARAGUAIA"
          latitude: "-8,30361111"
          longitude: "-49,28277777"
          altitude: "175.74"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A431
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "06-04-2008"
          estação.meteorológica: "A431"
          nome: "CONDE"
          latitude: "-12,03583333"
          longitude: "-37,68388888"
          altitude: "31.9"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A557
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-10-2012"
          estação.meteorológica: "A557"
          nome: "CORONEL PACHECO"
          latitude: "-21,54666666"
          longitude: "-43,26111111"
          altitude: "411.14"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A374
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-03-2018"
          estação.meteorológica: "A374"
          nome: "CORRENTE"
          latitude: "-10,42916666"
          longitude: "-45,17305554"
          altitude: "452"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A416
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-11-2007"
          estação.meteorológica: "A416"
          nome: "CORRENTINA"
          latitude: "-13,33249999"
          longitude: "-44,61749999"
          altitude: "551.71"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A724
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-10-2006"
          estação.meteorológica: "A724"
          nome: "CORUMBA"
          latitude: "-18,99666666"
          longitude: "-57,63749999"
          altitude: "111.73"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A355
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-09-2008"
          estação.meteorológica: "A355"
          nome: "CORURIPE"
          latitude: "-10,1286111"
          longitude: "-36,28638888"
          altitude: "82.39"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A760
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-12-2012"
          estação.meteorológica: "A760"
          nome: "COSTA RICA"
          latitude: "-18,49277777"
          longitude: "-53,17138888"
          altitude: "727.34"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A919
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-05-2007"
          estação.meteorológica: "A919"
          nome: "COTRIGUACU"
          latitude: "-9,90638888"
          longitude: "-58,57222221"
          altitude: "265"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A720
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-11-2006"
          estação.meteorológica: "A720"
          nome: "COXIM"
          latitude: "-18,51222222"
          longitude: "-54,7361111"
          altitude: "251.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A342
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-12-2008"
          estação.meteorológica: "A342"
          nome: "CRATEUS"
          latitude: "-5,18666666"
          longitude: "-40,67222221"
          altitude: "298.19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A036
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-12-2007"
          estação.meteorológica: "A036"
          nome: "CRISTALINA"
          latitude: "-16,78499999"
          longitude: "-47,61305555"
          altitude: "1211.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A056
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-01-2018"
          estação.meteorológica: "A056"
          nome: "CRISTALINA (FAZENDA SANTA MONICA)"
          latitude: "-16,39944444"
          longitude: "-47,62583332"
          altitude: "932"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A853
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-05-2007"
          estação.meteorológica: "A853"
          nome: "CRUZ ALTA"
          latitude: "-28,60333333"
          longitude: "-53,6736111"
          altitude: "426.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A406
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-01-2003"
          estação.meteorológica: "A406"
          nome: "CRUZ DAS ALMAS"
          latitude: "-12,67555554"
          longitude: "-39,08944444"
          altitude: "219.76"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A108
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-05-2015"
          estação.meteorológica: "A108"
          nome: "CRUZEIRO DO SUL"
          latitude: "-7,61055555"
          longitude: "-72,6811111"
          altitude: "220"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A901
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "07-12-2002"
          estação.meteorológica: "A901"
          nome: "CUIABA"
          latitude: "-15,60694444"
          longitude: "-56,06083333"
          altitude: "184"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A448
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-08-2015"
          estação.meteorológica: "A448"
          nome: "CURACA"
          latitude: "-9,00138888"
          longitude: "-39,9125"
          altitude: "370"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A807
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-01-2003"
          estação.meteorológica: "A807"
          nome: "CURITIBA"
          latitude: "-25,4486111"
          longitude: "-49,23055554"
          altitude: "922.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A860
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-02-2008"
          estação.meteorológica: "A860"
          nome: "CURITIBANOS"
          latitude: "-27,2886111"
          longitude: "-50,60416666"
          altitude: "978.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A538
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-12-2006"
          estação.meteorológica: "A538"
          nome: "CURVELO"
          latitude: "-18,74777777"
          longitude: "-44,45388888"
          altitude: "669.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A443
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-07-2008"
          estação.meteorológica: "A443"
          nome: "DELFINO"
          latitude: "-10,455"
          longitude: "-41,20694444"
          altitude: "646.24"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A849
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-03-2008"
          estação.meteorológica: "A849"
          nome: "DIAMANTE DO NORTE"
          latitude: "-22,63944444"
          longitude: "-52,89027777"
          altitude: "368.22"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A537
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-06-2007"
          estação.meteorológica: "A537"
          nome: "DIAMANTINA"
          latitude: "-18,231052"
          longitude: "-43,648269"
          altitude: "1359.25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A038
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-08-2008"
          estação.meteorológica: "A038"
          nome: "DIANOPOLIS"
          latitude: "-11,59444444"
          longitude: "-46,84722221"
          altitude: "727.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A848
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-05-2008"
          estação.meteorológica: "A848"
          nome: "DIONISIO CERQUEIRA"
          latitude: "-26,286562"
          longitude: "-53,633114"
          altitude: "807.54"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A564
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-10-2017"
          estação.meteorológica: "A564"
          nome: "DIVINOPOLIS"
          latitude: "-20,17333332"
          longitude: "-44,87499999"
          altitude: "796"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A843
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-03-2007"
          estação.meteorológica: "A843"
          nome: "DOIS VIZINHOS"
          latitude: "-25,69916666"
          longitude: "-53,09527777"
          altitude: "545.95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A252
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-03-2018"
          estação.meteorológica: "A252"
          nome: "DOM ELISEU"
          latitude: "-4,28055554"
          longitude: "-47,56388888"
          altitude: "251"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A881
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-04-2010"
          estação.meteorológica: "A881"
          nome: "DOM PEDRITO"
          latitude: "-31,0025"
          longitude: "-54,61805554"
          altitude: "150"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A536
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-05-2007"
          estação.meteorológica: "A536"
          nome: "DORES DO INDAIA"
          latitude: "-19,48194443"
          longitude: "-45,59388888"
          altitude: "721.09"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A721
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-10-2006"
          estação.meteorológica: "A721"
          nome: "DOURADOS"
          latitude: "-22,19388888"
          longitude: "-54,91138888"
          altitude: "463.3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A762
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-11-2016"
          estação.meteorológica: "A762"
          nome: "DRACENA"
          latitude: "-21,45777777"
          longitude: "-51,55222222"
          altitude: "383"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A603
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-10-2002"
          estação.meteorológica: "A603"
          nome: "DUQUE DE CAXIAS - XEREM"
          latitude: "-22,58972221"
          longitude: "-43,28222221"
          altitude: "22"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A631
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-03-2017"
          estação.meteorológica: "A631"
          nome: "ECOPORANGA"
          latitude: "-18,29138888"
          longitude: "-40,73638888"
          altitude: "224"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A029
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-08-2017"
          estação.meteorológica: "A029"
          nome: "EDEIA"
          latitude: "-17,33694444"
          longitude: "-49,91472222"
          altitude: "608"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A109
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-08-2012"
          estação.meteorológica: "A109"
          nome: "EIRUNEPE"
          latitude: "-6,65027777"
          longitude: "-69,8686111"
          altitude: "121.54"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A140
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-09-2009"
          estação.meteorológica: "A140"
          nome: "EPITACIOLANDIA"
          latitude: "-11,02388888"
          longitude: "-68,73527777"
          altitude: "224.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A828
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-11-2006"
          estação.meteorológica: "A828"
          nome: "ERECHIM"
          latitude: "-27,65777777"
          longitude: "-52,30583333"
          altitude: "777.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A543
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-11-2007"
          estação.meteorológica: "A543"
          nome: "ESPINOSA"
          latitude: "-14,91222222"
          longitude: "-42,80861111"
          altitude: "565.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A224
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-02-2008"
          estação.meteorológica: "A224"
          nome: "ESTREITO"
          latitude: "-6,65333333"
          longitude: "-47,41833332"
          altitude: "182.96"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A442
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-03-2008"
          estação.meteorológica: "A442"
          nome: "EUCLIDES DA CUNHA"
          latitude: "-10,53722221"
          longitude: "-38,99666666"
          altitude: "431.96"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A217
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-11-2008"
          estação.meteorológica: "A217"
          nome: "FAROL de SANTANA"
          latitude: "-2,27083332"
          longitude: "-43,62416666"
          altitude: "9.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A138
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-09-2009"
          estação.meteorológica: "A138"
          nome: "FEIJO"
          latitude: "-8,14277777"
          longitude: "-70,3436111"
          altitude: "157.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A413
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-05-2007"
          estação.meteorológica: "A413"
          nome: "FEIRA DE SANTANA"
          latitude: "-12,1961111"
          longitude: "-38,96749999"
          altitude: "229.64"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A351
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "14-09-2008"
          estação.meteorológica: "A351"
          nome: "FLORESTA"
          latitude: "-8,59888888"
          longitude: "-38,58416666"
          altitude: "327.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A535
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-06-2008"
          estação.meteorológica: "A535"
          nome: "FLORESTAL"
          latitude: "-19,88527777"
          longitude: "-44,41694443"
          altitude: "753.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A311
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "17-11-2004"
          estação.meteorológica: "A311"
          nome: "FLORIANO"
          latitude: "-6,76138888"
          longitude: "-43,00333333"
          altitude: "126.39"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A806
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-01-2003"
          estação.meteorológica: "A806"
          nome: "FLORIANOPOLIS"
          latitude: "-27,6025"
          longitude: "-48,61999999"
          altitude: "4.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A524
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-08-2006"
          estação.meteorológica: "A524"
          nome: "FORMIGA"
          latitude: "-20,455"
          longitude: "-45,45388888"
          altitude: "878.14"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A452
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "01-06-2016"
          estação.meteorológica: "A452"
          nome: "FORMOSA DO RIO PRETO"
          latitude: "-11,05222222"
          longitude: "-45,20083333"
          altitude: "488"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A039
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-04-2008"
          estação.meteorológica: "A039"
          nome: "FORMOSO DO ARAGUAIA"
          latitude: "-11,88749999"
          longitude: "-49,60833333"
          altitude: "215.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A305
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "17-02-2003"
          estação.meteorológica: "A305"
          nome: "FORTALEZA"
          latitude: "-3,81583333"
          longitude: "-38,53777777"
          altitude: "29.55"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A846
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "14-02-2008"
          estação.meteorológica: "A846"
          nome: "FOZ DO IGUACU"
          latitude: "-25,60194444"
          longitude: "-54,48305554"
          altitude: "235.09"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A708
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "11-12-2002"
          estação.meteorológica: "A708"
          nome: "FRANCA"
          latitude: "-20,58444444"
          longitude: "-47,38249999"
          altitude: "1002.74"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A854
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-12-2007"
          estação.meteorológica: "A854"
          nome: "FREDERICO WESTPHALEN"
          latitude: "-27,39555555"
          longitude: "-53,42944443"
          altitude: "489.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A046
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "DF"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-09-2014"
          estação.meteorológica: "A046"
          nome: "GAMA (PONTE ALTA)"
          latitude: "-15,93527777"
          longitude: "-48,13749999"
          altitude: "990"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A322
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-07-2007"
          estação.meteorológica: "A322"
          nome: "GARANHUNS"
          latitude: "-8,91083333"
          longitude: "-36,49333333"
          altitude: "827.78"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A930
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "03-06-2008"
          estação.meteorológica: "A930"
          nome: "GAUCHA DO NORTE"
          latitude: "-13,18472221"
          longitude: "-53,2575"
          altitude: "375.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A875
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-04-2008"
          estação.meteorológica: "A875"
          nome: "GENERAL CARNEIRO"
          latitude: "-26,3986111"
          longitude: "-51,35361111"
          altitude: "1009.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A364
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "15-05-2009"
          estação.meteorológica: "A364"
          nome: "GILBUES"
          latitude: "-9,87527777"
          longitude: "-45,34583333"
          altitude: "425.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A022
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-06-2007"
          estação.meteorológica: "A022"
          nome: "GOIANESIA"
          latitude: "-15,22027777"
          longitude: "-48,98999999"
          altitude: "667.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A002
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "28-05-2001"
          estação.meteorológica: "A002"
          nome: "GOIANIA"
          latitude: "-16,64277777"
          longitude: "-49,22027777"
          altitude: "727.3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A014
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-07-2007"
          estação.meteorológica: "A014"
          nome: "GOIAS"
          latitude: "-15,93972221"
          longitude: "-50,14138888"
          altitude: "512.86"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A825
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "18-10-2006"
          estação.meteorológica: "A825"
          nome: "GOIOERE"
          latitude: "-24,18388888"
          longitude: "-53,04888888"
          altitude: "481"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A532
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-05-2007"
          estação.meteorológica: "A532"
          nome: "GOVERNADOR VALADARES"
          latitude: "-18,83027777"
          longitude: "-41,97694443"
          altitude: "198.24"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A207
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "09-09-2008"
          estação.meteorológica: "A207"
          nome: "GRAJAU"
          latitude: "-5,81611111"
          longitude: "-46,16222222"
          altitude: "232.29"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A426
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-04-2008"
          estação.meteorológica: "A426"
          nome: "GUANAMBI"
          latitude: "-14,20805555"
          longitude: "-42,74972221"
          altitude: "552.23"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A533
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "01-06-2007"
          estação.meteorológica: "A533"
          nome: "GUANHAES"
          latitude: "-18,78694444"
          longitude: "-42,94305555"
          altitude: "852.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A314
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-05-2007"
          estação.meteorológica: "A314"
          nome: "GUARAMIRANGA"
          latitude: "-4,22916666"
          longitude: "-38,95888888"
          altitude: "865.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A906
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-12-2002"
          estação.meteorológica: "A906"
          nome: "GUARANTA DO NORTE"
          latitude: "-9,9525"
          longitude: "-54,89777777"
          altitude: "283.58"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A546
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-2007"
          estação.meteorológica: "A546"
          nome: "GUARDA-MOR"
          latitude: "-17,56138888"
          longitude: "-47,19916666"
          altitude: "997.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A932
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-01-2008"
          estação.meteorológica: "A932"
          nome: "GUIRATINGA"
          latitude: "-16,34166666"
          longitude: "-53,76611111"
          altitude: "525.43"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A019
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-12-2006"
          estação.meteorológica: "A019"
          nome: "GURUPI"
          latitude: "-11,74499999"
          longitude: "-49,05166666"
          altitude: "274"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A112
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-04-2008"
          estação.meteorológica: "A112"
          nome: "HUMAITA"
          latitude: "-7,5525"
          longitude: "-63,07138888"
          altitude: "53.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A349
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-10-2008"
          estação.meteorológica: "A349"
          nome: "IBIMIRIM"
          latitude: "-8,50944444"
          longitude: "-37,71166666"
          altitude: "434.23"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A555
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-06-2008"
          estação.meteorológica: "A555"
          nome: "IBIRITE (ROLA MOCA)"
          latitude: "-20,03138888"
          longitude: "-44,01111111"
          altitude: "1198.82"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A883
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "12-12-2012"
          estação.meteorológica: "A883"
          nome: "IBIRUBA"
          latitude: "-28,65333333"
          longitude: "-53,11194444"
          altitude: "455.27"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A737
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-11-2007"
          estação.meteorológica: "A737"
          nome: "IBITINGA"
          latitude: "-21,85555555"
          longitude: "-48,79972221"
          altitude: "496.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A439
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-04-2008"
          estação.meteorológica: "A439"
          nome: "IBOTIRAMA"
          latitude: "-12,19305555"
          longitude: "-43,21333333"
          altitude: "425.12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A824
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "15-11-2006"
          estação.meteorológica: "A824"
          nome: "ICARAIMA"
          latitude: "-23,39027777"
          longitude: "-53,63583333"
          altitude: "381.29"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A712
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-07-2006"
          estação.meteorológica: "A712"
          nome: "IGUAPE"
          latitude: "-24,67166666"
          longitude: "-47,54583333"
          altitude: "2.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A319
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-05-2007"
          estação.meteorológica: "A319"
          nome: "IGUATU"
          latitude: "-6,39638888"
          longitude: "-39,26888888"
          altitude: "221.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A410
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-01-2003"
          estação.meteorológica: "A410"
          nome: "ILHEUS"
          latitude: "-14,65888888"
          longitude: "-39,18138888"
          altitude: "80.21"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A225
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-02-2008"
          estação.meteorológica: "A225"
          nome: "IMPERATRIZ"
          latitude: "-5,55583333"
          longitude: "-47,45972222"
          altitude: "117.96"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A823
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "15-10-2006"
          estação.meteorológica: "A823"
          nome: "INACIO MARTINS"
          latitude: "-25,56777777"
          longitude: "-51,07805554"
          altitude: "1208.85"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A817
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "01-07-2006"
          estação.meteorológica: "A817"
          nome: "INDAIAL"
          latitude: "-26,91361111"
          longitude: "-49,26805554"
          altitude: "72.24"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A372
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-11-2017"
          estação.meteorológica: "A372"
          nome: "IPANGUACU"
          latitude: "-5,53499999"
          longitude: "-36,87222221"
          altitude: "19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A713
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-08-2006"
          estação.meteorológica: "A713"
          nome: "IPERO"
          latitude: "-23,4261111"
          longitude: "-47,58555555"
          altitude: "609.33"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A445
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-06-2009"
          estação.meteorológica: "A445"
          nome: "IPIAU"
          latitude: "-14,17138888"
          longitude: "-39,69249999"
          altitude: "132.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A028
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-06-2013"
          estação.meteorológica: "A028"
          nome: "IPORA"
          latitude: "-16,42305554"
          longitude: "-51,14888888"
          altitude: "610.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A424
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-03-2008"
          estação.meteorológica: "A424"
          nome: "IRECE"
          latitude: "-11,32888888"
          longitude: "-41,86444444"
          altitude: "768.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A451
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-04-2017"
          estação.meteorológica: "A451"
          nome: "ITABAIANA"
          latitude: "-10,67166666"
          longitude: "-37,47138888"
          altitude: "213"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A417
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-05-2007"
          estação.meteorológica: "A417"
          nome: "ITABAIANINHA"
          latitude: "-11,27249999"
          longitude: "-37,79499999"
          altitude: "204.8"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A408
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-01-2003"
          estação.meteorológica: "A408"
          nome: "ITABERABA"
          latitude: "-12,52416666"
          longitude: "-40,29972221"
          altitude: "250.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A121
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-04-2008"
          estação.meteorológica: "A121"
          nome: "ITACOATIARA"
          latitude: "-3,13333333"
          longitude: "-58,48277777"
          altitude: "41.54"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A231
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-02-2008"
          estação.meteorológica: "A231"
          nome: "ITAITUBA"
          latitude: "-4,27694443"
          longitude: "-55,99305555"
          altitude: "24.46"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A868
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-06-2010"
          estação.meteorológica: "A868"
          nome: "ITAJAI"
          latitude: "-26,95083333"
          longitude: "-48,76194444"
          altitude: "9.76"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A455
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-05-2016"
          estação.meteorológica: "A455"
          nome: "ITAMARAJU"
          latitude: "-17,00694444"
          longitude: "-39,55805555"
          altitude: "110"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A550
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "04-09-2007"
          estação.meteorológica: "A550"
          nome: "ITAOBIM"
          latitude: "-16,57555554"
          longitude: "-41,48555555"
          altitude: "271.63"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A015
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-02-2007"
          estação.meteorológica: "A015"
          nome: "ITAPACI"
          latitude: "-14,97972221"
          longitude: "-49,53944444"
          altitude: "551"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A446
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "24-06-2009"
          estação.meteorológica: "A446"
          nome: "ITAPETINGA"
          latitude: "-15,24472221"
          longitude: "-40,22944443"
          altitude: "271.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A714
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-07-2006"
          estação.meteorológica: "A714"
          nome: "ITAPEVA"
          latitude: "-23,98194443"
          longitude: "-48,88583333"
          altitude: "743.33"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A359
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "04-09-2008"
          estação.meteorológica: "A359"
          nome: "ITAPIPOCA"
          latitude: "-3,48416666"
          longitude: "-39,5886111"
          altitude: "104.49"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A739
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-11-2007"
          estação.meteorológica: "A739"
          nome: "ITAPIRA"
          latitude: "-22,415"
          longitude: "-46,80527777"
          altitude: "634.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A851
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-06-2007"
          estação.meteorológica: "A851"
          nome: "ITAPOA"
          latitude: "-26,08138888"
          longitude: "-48,64166666"
          altitude: "6.18"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A373
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-11-2017"
          estação.meteorológica: "A373"
          nome: "ITAPORANGA"
          latitude: "-7,31833332"
          longitude: "-38,14083333"
          altitude: "292"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A752
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-05-2008"
          estação.meteorológica: "A752"
          nome: "ITAQUIRAI"
          latitude: "-23,44944444"
          longitude: "-54,18194443"
          altitude: "337.82"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A251
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-08-2017"
          estação.meteorológica: "A251"
          nome: "ITAUBAL"
          latitude: "0,56777777"
          longitude: "-50,8236111"
          altitude: "21"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A933
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "13-08-2008"
          estação.meteorológica: "A933"
          nome: "ITIQUIRA"
          latitude: "-17,17499999"
          longitude: "-54,50166666"
          altitude: "593.12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A407
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-02-2003"
          estação.meteorológica: "A407"
          nome: "ITIRUCU"
          latitude: "-13,52777777"
          longitude: "-40,11972221"
          altitude: "757.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A512
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-05-2006"
          estação.meteorológica: "A512"
          nome: "ITUIUTABA"
          latitude: "-18,95277777"
          longitude: "-49,52499999"
          altitude: "540.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A035
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-10-2007"
          estação.meteorológica: "A035"
          nome: "ITUMBIARA"
          latitude: "-18,40972222"
          longitude: "-49,19194444"
          altitude: "491.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A863
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-03-2008"
          estação.meteorológica: "A863"
          nome: "ITUPORANGA"
          latitude: "-27,41833332"
          longitude: "-49,64694444"
          altitude: "479.79"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A753
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-07-2008"
          estação.meteorológica: "A753"
          nome: "ITUVERAVA"
          latitude: "-20,35972222"
          longitude: "-47,77527777"
          altitude: "610.58"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A818
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-2006"
          estação.meteorológica: "A818"
          nome: "IVAI"
          latitude: "-25,01083333"
          longitude: "-50,85388888"
          altitude: "803.58"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A709
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-02-2003"
          estação.meteorológica: "A709"
          nome: "IVINHEMA"
          latitude: "-22,30055555"
          longitude: "-53,82277777"
          altitude: "377.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A440
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-04-2008"
          estação.meteorológica: "A440"
          nome: "JACOBINA"
          latitude: "-11,205"
          longitude: "-40,465"
          altitude: "440.78"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A358
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "09-09-2008"
          estação.meteorológica: "A358"
          nome: "JAGUARIBE"
          latitude: "-5,90555555"
          longitude: "-38,62777777"
          altitude: "149.31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A339
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-11-2007"
          estação.meteorológica: "A339"
          nome: "JAGUARUANA"
          latitude: "-4,83777777"
          longitude: "-37,69972221"
          altitude: "12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A733
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-08-2007"
          estação.meteorológica: "A733"
          nome: "JALES"
          latitude: "-20,165"
          longitude: "-50,59499999"
          altitude: "460.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A559
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-06-2016"
          estação.meteorológica: "A559"
          nome: "JANUARIA"
          latitude: "-15,44805555"
          longitude: "-44,36638888"
          altitude: "468"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A871
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-02-2008"
          estação.meteorológica: "A871"
          nome: "JAPIRA"
          latitude: "-23,77333332"
          longitude: "-50,18055554"
          altitude: "692.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A758
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-08-2011"
          estação.meteorológica: "A758"
          nome: "JARDIM"
          latitude: "-21,4786111"
          longitude: "-56,13777777"
          altitude: "252.47"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A016
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-05-2007"
          estação.meteorológica: "A016"
          nome: "JATAI"
          latitude: "-17,9236111"
          longitude: "-51,71749999"
          altitude: "670.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A450
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "12-08-2015"
          estação.meteorológica: "A450"
          nome: "JEREMOABO"
          latitude: "-10,08083332"
          longitude: "-38,34583333"
          altitude: "261"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A841
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-09-2007"
          estação.meteorológica: "A841"
          nome: "JOACABA"
          latitude: "-27,16916666"
          longitude: "-51,55888888"
          altitude: "767.63"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A320
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "20-07-2007"
          estação.meteorológica: "A320"
          nome: "JOAO PESSOA"
          latitude: "-7,16527777"
          longitude: "-34,81555555"
          altitude: "33.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A553
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-07-2007"
          estação.meteorológica: "A553"
          nome: "JOAO PINHEIRO"
          latitude: "-17,78444444"
          longitude: "-46,11944443"
          altitude: "877.05"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A821
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-11-2006"
          estação.meteorológica: "A821"
          nome: "JOAQUIM TAVORA"
          latitude: "-23,50527777"
          longitude: "-49,94638888"
          altitude: "512.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A735
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-09-2007"
          estação.meteorológica: "A735"
          nome: "JOSE BONIFACIO"
          latitude: "-21,08555555"
          longitude: "-49,92027777"
          altitude: "408.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A914
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "01-11-2006"
          estação.meteorológica: "A914"
          nome: "JUARA"
          latitude: "-11,28027777"
          longitude: "-57,52666666"
          altitude: "263.43"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A920
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-11-2006"
          estação.meteorológica: "A920"
          nome: "JUINA"
          latitude: "-11,37499999"
          longitude: "-58,77472221"
          altitude: "365.39"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A518
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-05-2007"
          estação.meteorológica: "A518"
          nome: "JUIZ DE FORA"
          latitude: "-21,76999999"
          longitude: "-43,36444444"
          altitude: "936.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A749
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "15-06-2008"
          estação.meteorológica: "A749"
          nome: "JUTI"
          latitude: "-22,85722222"
          longitude: "-54,60555555"
          altitude: "375.18"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A111
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "26-07-2008"
          estação.meteorológica: "A111"
          nome: "LABREA"
          latitude: "-7,26055555"
          longitude: "-64,7886111"
          altitude: "61.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A865
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-11-2014"
          estação.meteorológica: "A865"
          nome: "LAGES"
          latitude: "-27,80222222"
          longitude: "-50,33555555"
          altitude: "952.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A055
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-11-2016"
          estação.meteorológica: "A055"
          nome: "LAGOA DA CONFUSAO"
          latitude: "-10,828286"
          longitude: "-49,847882"
          altitude: "178"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A844
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-03-2007"
          estação.meteorológica: "A844"
          nome: "LAGOA VERMELHA"
          latitude: "-28,222381"
          longitude: "-51,512845"
          altitude: "833.83"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B804
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "06-08-2016"
          estação.meteorológica: "B804"
          nome: "LARANJEIRAS DO SUL"
          latitude: "-25,37138888"
          longitude: "-52,40083333"
          altitude: "889"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A425
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "04-04-2008"
          estação.meteorológica: "A425"
          nome: "LENCOIS"
          latitude: "-12,55777777"
          longitude: "-41,38888888"
          altitude: "438.09"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A614
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-10-2006"
          estação.meteorológica: "A614"
          nome: "LINHARES"
          latitude: "-19,35694444"
          longitude: "-40,0686111"
          altitude: "40"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A727
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-09-2006"
          estação.meteorológica: "A727"
          nome: "LINS"
          latitude: "-21,66611111"
          longitude: "-49,73472221"
          altitude: "460.65"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A404
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-04-2002"
          estação.meteorológica: "A404"
          nome: "LUIZ EDUARDO MAGALHAES"
          latitude: "-12,1525"
          longitude: "-45,82972221"
          altitude: "760.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A012
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-10-2006"
          estação.meteorológica: "A012"
          nome: "LUZIANIA"
          latitude: "-16,26055555"
          longitude: "-47,96694443"
          altitude: "1000.82"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A866
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "31-05-2008"
          estação.meteorológica: "A866"
          nome: "Laguna  - Farol de Santa Marta"
          latitude: "-28,60444444"
          longitude: "-48,81333333"
          altitude: "34.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A608
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-09-2006"
          estação.meteorológica: "A608"
          nome: "MACAE"
          latitude: "-22,3761111"
          longitude: "-41,81194444"
          altitude: "28"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A412
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-02-2003"
          estação.meteorológica: "A412"
          nome: "MACAJUBA"
          latitude: "-12,13166666"
          longitude: "-40,35416666"
          altitude: "360"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A249
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-12-2013"
          estação.meteorológica: "A249"
          nome: "MACAPA"
          latitude: "0,03499999"
          longitude: "-51,08888888"
          altitude: "16.62"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A317
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "05-01-2007"
          estação.meteorológica: "A317"
          nome: "MACAU"
          latitude: "-5,15111111"
          longitude: "-36,57305554"
          altitude: "17.37"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A303
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-02-2003"
          estação.meteorológica: "A303"
          nome: "MACEIO"
          latitude: "-9,55111111"
          longitude: "-35,77027777"
          altitude: "84.12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A567
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-07-2017"
          estação.meteorológica: "A567"
          nome: "MACHADO"
          latitude: "-21,68083332"
          longitude: "-45,94444444"
          altitude: "969"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A864
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-02-2009"
          estação.meteorológica: "A864"
          nome: "MAJOR VIEIRA"
          latitude: "-26,3936111"
          longitude: "-50,36333333"
          altitude: "799.58"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A820
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-11-2006"
          estação.meteorológica: "A820"
          nome: "MAL, CANDIDO RONDON"
          latitude: "-24,53333333"
          longitude: "-54,01916666"
          altitude: "392.07"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A119
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-04-2008"
          estação.meteorológica: "A119"
          nome: "MANACAPURU"
          latitude: "-3,29472221"
          longitude: "-60,62833332"
          altitude: "36.57"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A101
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-05-2000"
          estação.meteorológica: "A101"
          nome: "MANAUS"
          latitude: "-3,10333333"
          longitude: "-60,01638888"
          altitude: "61.25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A556
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-09-2010"
          estação.meteorológica: "A556"
          nome: "MANHUACU"
          latitude: "-20,26333333"
          longitude: "-42,18277777"
          altitude: "819.47"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A133
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-12-2011"
          estação.meteorológica: "A133"
          nome: "MANICORE"
          latitude: "-5,7886111"
          longitude: "-61,28833333"
          altitude: "40.64"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A540
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-07-2007"
          estação.meteorológica: "A540"
          nome: "MANTENA"
          latitude: "-18,78055554"
          longitude: "-40,98638888"
          altitude: "254.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A240
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "24-06-2009"
          estação.meteorológica: "A240"
          nome: "MARABA"
          latitude: "-5,36638888"
          longitude: "-49,05111111"
          altitude: "116.58"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A731
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-12-2006"
          estação.meteorológica: "A731"
          nome: "MARACAJU"
          latitude: "-21,60916666"
          longitude: "-55,17749999"
          altitude: "388.94"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A438
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-06-2008"
          estação.meteorológica: "A438"
          nome: "MARAU"
          latitude: "-13,90694444"
          longitude: "-38,97222221"
          altitude: "6.24"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A137
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "26-10-2009"
          estação.meteorológica: "A137"
          nome: "MARECHAL THAUMATURGO"
          latitude: "-8,95"
          longitude: "-72,78666666"
          altitude: "220.98"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A531
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-11-2006"
          estação.meteorológica: "A531"
          nome: "MARIA DA FE"
          latitude: "-22,31444444"
          longitude: "-45,37305554"
          altitude: "1281.43"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A041
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-11-2012"
          estação.meteorológica: "A041"
          nome: "MARIANOPOLIS DO TO"
          latitude: "-9,57638888"
          longitude: "-49,72333332"
          altitude: "186.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A632
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-03-2017"
          estação.meteorológica: "A632"
          nome: "MARILANDIA"
          latitude: "-19,40722222"
          longitude: "-40,53972221"
          altitude: "95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A763
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-05-2017"
          estação.meteorológica: "A763"
          nome: "MARILIA"
          latitude: "-22,23527777"
          longitude: "-49,965"
          altitude: "660"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A835
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "20-11-2006"
          estação.meteorológica: "A835"
          nome: "MARINGA"
          latitude: "-23,40527777"
          longitude: "-51,93277777"
          altitude: "548.51"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A040
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-10-2012"
          estação.meteorológica: "A040"
          nome: "MATEIROS"
          latitude: "-10,43444444"
          longitude: "-45,92194443"
          altitude: "791"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A122
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-04-2008"
          estação.meteorológica: "A122"
          nome: "MAUES"
          latitude: "-3,39888888"
          longitude: "-57,67388888"
          altitude: "25.49"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A209
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-02-2008"
          estação.meteorológica: "A209"
          nome: "MEDICILANDIA"
          latitude: "-3,51083333"
          longitude: "-52,96333333"
          altitude: "251.68"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A246
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-09-2010"
          estação.meteorológica: "A246"
          nome: "MINA DO PALITO"
          latitude: "-6,31999999"
          longitude: "-55,78777777"
          altitude: "259.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A026
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-11-2007"
          estação.meteorológica: "A026"
          nome: "MINEIROS"
          latitude: "-17,45472222"
          longitude: "-52,60111111"
          altitude: "862"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A722
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-11-2006"
          estação.meteorológica: "A722"
          nome: "MIRANDA"
          latitude: "-20,39555555"
          longitude: "-56,43166666"
          altitude: "132.49"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A539
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-11-2007"
          estação.meteorológica: "A539"
          nome: "MOCAMBINHO"
          latitude: "-15,08583333"
          longitude: "-44,01611111"
          altitude: "454"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A526
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-06-2007"
          estação.meteorológica: "A526"
          nome: "MONTALVANIA"
          latitude: "-14,40833333"
          longitude: "-44,40416666"
          altitude: "519.52"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A239
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-07-2012"
          estação.meteorológica: "A239"
          nome: "MONTE ALEGRE"
          latitude: "-2"
          longitude: "-54,07638888"
          altitude: "100.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A032
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-06-2007"
          estação.meteorológica: "A032"
          nome: "MONTE ALEGRE DE GOIAS"
          latitude: "-13,25361111"
          longitude: "-46,89027777"
          altitude: "552"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A509
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-12-2004"
          estação.meteorológica: "A509"
          nome: "MONTE VERDE"
          latitude: "-22,86166666"
          longitude: "-46,04333333"
          altitude: "1544.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A334
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-08-2007"
          estação.meteorológica: "A334"
          nome: "MONTEIRO"
          latitude: "-7,89444444"
          longitude: "-37,12472221"
          altitude: "606.39"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A506
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-12-2002"
          estação.meteorológica: "A506"
          nome: "MONTES CLAROS"
          latitude: "-16,68638888"
          longitude: "-43,84388888"
          altitude: "645.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A332
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-08-2007"
          estação.meteorológica: "A332"
          nome: "MORADA NOVA"
          latitude: "-5,0911111"
          longitude: "-38,36472222"
          altitude: "93"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A873
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-03-2008"
          estação.meteorológica: "A873"
          nome: "MORRETES"
          latitude: "-25,50888888"
          longitude: "-48,80861111"
          altitude: "50.31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A003
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-05-2001"
          estação.meteorológica: "A003"
          nome: "MORRINHOS"
          latitude: "-17,74499999"
          longitude: "-49,10166666"
          altitude: "751.09"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A318
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-05-2007"
          estação.meteorológica: "A318"
          nome: "MOSSORO"
          latitude: "-4,90416666"
          longitude: "-37,36694443"
          altitude: "29.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A878
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "10-03-2008"
          estação.meteorológica: "A878"
          nome: "MOSTARDAS"
          latitude: "-31,24833333"
          longitude: "-50,90638888"
          altitude: "3.82"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A517
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-08-2006"
          estação.meteorológica: "A517"
          nome: "MURIAE"
          latitude: "-21,105"
          longitude: "-42,37583332"
          altitude: "282.79"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A304
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-02-2003"
          estação.meteorológica: "A304"
          nome: "NATAL"
          latitude: "-5,83722221"
          longitude: "-35,20805555"
          altitude: "47.46"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A717
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-08-2006"
          estação.meteorológica: "A717"
          nome: "NHUMIRIM"
          latitude: "-18,9886111"
          longitude: "-56,62277777"
          altitude: "102.26"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A627
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-07-2018"
          estação.meteorológica: "A627"
          nome: "NITEROI"
          latitude: "-22,86749999"
          longitude: "-43,10194444"
          altitude: "6"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A453
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-03-2017"
          estação.meteorológica: "A453"
          nome: "NOSSA SENHORA DA GLORIA"
          latitude: "-10,20777777"
          longitude: "-37,43194443"
          altitude: "271"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A842
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "07-02-2007"
          estação.meteorológica: "A842"
          nome: "NOVA FATIMA"
          latitude: "-23,41527777"
          longitude: "-50,57777777"
          altitude: "664.31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A624
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-09-2010"
          estação.meteorológica: "A624"
          nome: "NOVA FRIBURGO - SALINAS"
          latitude: "-22,33472221"
          longitude: "-42,67694443"
          altitude: "1070"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A928
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-04-2008"
          estação.meteorológica: "A928"
          nome: "NOVA MARINGA"
          latitude: "-13,0386111"
          longitude: "-57,09222221"
          altitude: "334.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A563
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-11-2016"
          estação.meteorológica: "A563"
          nome: "NOVA PORTEIRINHA (JANAUBA)"
          latitude: "-15,80277777"
          longitude: "-43,29694444"
          altitude: "532"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A822
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-12-2006"
          estação.meteorológica: "A822"
          nome: "NOVA TEBAS"
          latitude: "-24,43388888"
          longitude: "-51,95388888"
          altitude: "660"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A929
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "12-04-2008"
          estação.meteorológica: "A929"
          nome: "NOVA UBIRATA"
          latitude: "-13,41111111"
          longitude: "-54,75222222"
          altitude: "466.48"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A144
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-07-2019"
          estação.meteorológica: "A144"
          nome: "NOVO ARIPUANA"
          latitude: "-8,0911111"
          longitude: "-60,38055554"
          altitude: "45"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A816
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-09-2008"
          estação.meteorológica: "A816"
          nome: "NOVO HORIZONTE"
          latitude: "-26,40638888"
          longitude: "-52,85027777"
          altitude: "943.57"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A235
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "22-07-2008"
          estação.meteorológica: "A235"
          nome: "NOVO REPARTIMENTO"
          latitude: "-4,24388888"
          longitude: "-49,93944444"
          altitude: "100.76"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A232
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "04-07-2012"
          estação.meteorológica: "A232"
          nome: "OBIDOS"
          latitude: "-1,88083332"
          longitude: "-55,51972221"
          altitude: "89.64"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A354
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-07-2008"
          estação.meteorológica: "A354"
          nome: "OEIRAS"
          latitude: "-6,97416666"
          longitude: "-42,14694444"
          altitude: "154.03"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A242
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-09-2008"
          estação.meteorológica: "A242"
          nome: "OIAPOQUE"
          latitude: "3,81361111"
          longitude: "-51,8625"
          altitude: "15.14"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A570
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-10-2017"
          estação.meteorológica: "A570"
          nome: "OLIVEIRA"
          latitude: "-20,715"
          longitude: "-44,86444444"
          altitude: "1025"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A366
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-08-2010"
          estação.meteorológica: "A366"
          nome: "OURICURI"
          latitude: "-7,88583333"
          longitude: "-40,10277777"
          altitude: "457.85"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A716
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-08-2006"
          estação.meteorológica: "A716"
          nome: "OURINHOS"
          latitude: "-23,00055555"
          longitude: "-49,84333333"
          altitude: "500"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A513
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-07-2006"
          estação.meteorológica: "A513"
          nome: "OURO BRANCO"
          latitude: "-20,55666666"
          longitude: "-43,75611111"
          altitude: "1048.2"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A210
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-02-2008"
          estação.meteorológica: "A210"
          nome: "PACAJA"
          latitude: "-3,8436111"
          longitude: "-50,63805555"
          altitude: "89.02"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A357
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-09-2008"
          estação.meteorológica: "A357"
          nome: "PALMARES"
          latitude: "-8,66666666"
          longitude: "-35,56805554"
          altitude: "164.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A009
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-12-2004"
          estação.meteorológica: "A009"
          nome: "PALMAS"
          latitude: "-10,14777777"
          longitude: "-48,31444444"
          altitude: "267"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A856
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-02-2008"
          estação.meteorológica: "A856"
          nome: "PALMEIRA DAS MISSOES"
          latitude: "-27,92027777"
          longitude: "-53,31805554"
          altitude: "614.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A327
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "10-07-2007"
          estação.meteorológica: "A327"
          nome: "PALMEIRA DOS INDIOS"
          latitude: "-9,42027777"
          longitude: "-36,62027777"
          altitude: "278.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A323
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-07-2007"
          estação.meteorológica: "A323"
          nome: "PAO DE ACUCAR"
          latitude: "-9,74916666"
          longitude: "-37,43083332"
          altitude: "20.83"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A571
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-03-2018"
          estação.meteorológica: "A571"
          nome: "PARACATU"
          latitude: "-17,24444444"
          longitude: "-46,88166666"
          altitude: "705"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A212
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-10-2007"
          estação.meteorológica: "A212"
          nome: "PARAGOMINAS"
          latitude: "-2,90055555"
          longitude: "-47,49499999"
          altitude: "88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A010
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-03-2005"
          estação.meteorológica: "A010"
          nome: "PARANA"
          latitude: "-12,615"
          longitude: "-47,87194443"
          altitude: "284.96"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A710
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-11-2006"
          estação.meteorológica: "A710"
          nome: "PARANAIBA"
          latitude: "-19,69555555"
          longitude: "-51,18166666"
          altitude: "408.06"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A850
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "03-03-2008"
          estação.meteorológica: "A850"
          nome: "PARANAPOEMA"
          latitude: "-22,65833333"
          longitude: "-52,13444444"
          altitude: "308.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A915
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-12-2006"
          estação.meteorológica: "A915"
          nome: "PARANATINGA"
          latitude: "-14,42138888"
          longitude: "-54,0361111"
          altitude: "476.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A047
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "DF"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-02-2017"
          estação.meteorológica: "A047"
          nome: "PARANOA (COOPA-DF)"
          latitude: "-16,01222222"
          longitude: "-47,5575"
          altitude: "1043"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A619
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-11-2006"
          estação.meteorológica: "A619"
          nome: "PARATY"
          latitude: "-23,2236111"
          longitude: "-44,72694443"
          altitude: "3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A027
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-03-2008"
          estação.meteorológica: "A027"
          nome: "PARAUNA"
          latitude: "-16,9625"
          longitude: "-50,42555554"
          altitude: "678.74"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A123
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "10-04-2008"
          estação.meteorológica: "A123"
          nome: "PARINTINS"
          latitude: "-2,63916666"
          longitude: "-56,75611111"
          altitude: "18.72"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A308
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "05-02-2003"
          estação.meteorológica: "A308"
          nome: "PARNAIBA"
          latitude: "-3,08666666"
          longitude: "-41,78305554"
          altitude: "52.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B810
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-02-2025"
          estação.meteorológica: "B810"
          nome: "PARQUE ELDORADO"
          latitude: "-30,09666666"
          longitude: "-51,67388888"
          altitude: "50"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A102
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "04-08-2008"
          estação.meteorológica: "A102"
          nome: "PARQUE ESTADUAL CHANDLESS"
          latitude: "-9,35833333"
          longitude: "-69,92638888"
          altitude: "184.51"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A529
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-05-2007"
          estação.meteorológica: "A529"
          nome: "PASSA QUATRO"
          latitude: "-22,39583333"
          longitude: "-44,96194444"
          altitude: "1017.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A839
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-11-2006"
          estação.meteorológica: "A839"
          nome: "PASSO FUNDO"
          latitude: "-28,22666666"
          longitude: "-52,40361111"
          altitude: "680.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A516
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-07-2006"
          estação.meteorológica: "A516"
          nome: "PASSOS"
          latitude: "-20,74527777"
          longitude: "-46,63388888"
          altitude: "781.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A321
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-07-2007"
          estação.meteorológica: "A321"
          nome: "PATOS"
          latitude: "-7,07972221"
          longitude: "-37,27277777"
          altitude: "263.66"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A562
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-05-2017"
          estação.meteorológica: "A562"
          nome: "PATOS DE MINAS"
          latitude: "-18,52055554"
          longitude: "-46,44055555"
          altitude: "950"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A523
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-08-2006"
          estação.meteorológica: "A523"
          nome: "PATROCINIO"
          latitude: "-18,99666666"
          longitude: "-46,98583333"
          altitude: "978.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A330
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-08-2007"
          estação.meteorológica: "A330"
          nome: "PAULISTANA"
          latitude: "-8,13222221"
          longitude: "-41,14305555"
          altitude: "376"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A020
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "22-01-2007"
          estação.meteorológica: "A020"
          nome: "PEDRO AFONSO"
          latitude: "-8,9686111"
          longitude: "-48,17722221"
          altitude: "189.71"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A018
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-11-2006"
          estação.meteorológica: "A018"
          nome: "PEIXE"
          latitude: "-12,01527777"
          longitude: "-48,54444444"
          altitude: "250.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A307
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "20-02-2003"
          estação.meteorológica: "A307"
          nome: "PETROLINA"
          latitude: "-9,38833333"
          longitude: "-40,52333332"
          altitude: "372.72"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A430
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-05-2008"
          estação.meteorológica: "A430"
          nome: "PIATA"
          latitude: "-13,15555555"
          longitude: "-41,77416666"
          altitude: "1283.95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A610
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-10-2006"
          estação.meteorológica: "A610"
          nome: "PICO DO COUTO"
          latitude: "-22,46472222"
          longitude: "-43,29138888"
          altitude: "1777"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A343
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-12-2008"
          estação.meteorológica: "A343"
          nome: "PICOS"
          latitude: "-7,0711111"
          longitude: "-41,40416666"
          altitude: "232.91"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A726
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-09-2006"
          estação.meteorológica: "A726"
          nome: "PIRACICABA"
          latitude: "-22,70305555"
          longitude: "-47,62333332"
          altitude: "566.46"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A371
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-09-2017"
          estação.meteorológica: "A371"
          nome: "PIRANHAS"
          latitude: "-9,62222221"
          longitude: "-37,76722221"
          altitude: "187"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A545
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-07-2007"
          estação.meteorológica: "A545"
          nome: "PIRAPORA"
          latitude: "-17,258064"
          longitude: "-44,835556"
          altitude: "505.32"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A033
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-10-2007"
          estação.meteorológica: "A033"
          nome: "PIRES DO RIO"
          latitude: "-17,30416666"
          longitude: "-48,28416666"
          altitude: "757.27"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A335
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-08-2007"
          estação.meteorológica: "A335"
          nome: "PIRIPIRI"
          latitude: "-4,2761111"
          longitude: "-41,79444444"
          altitude: "157.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A051
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "05-04-2016"
          estação.meteorológica: "A051"
          nome: "PIUM"
          latitude: "-10,47694443"
          longitude: "-49,62944443"
          altitude: "161"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A211
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "13-02-2008"
          estação.meteorológica: "A211"
          nome: "PLACAS"
          latitude: "-3,86416666"
          longitude: "-54,21638888"
          altitude: "100.45"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A855
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-11-2007"
          estação.meteorológica: "A855"
          nome: "PLANALTO"
          latitude: "-25,72194443"
          longitude: "-53,74805555"
          altitude: "399.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A419
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-04-2008"
          estação.meteorológica: "A419"
          nome: "POCO VERDE"
          latitude: "-10,73805555"
          longitude: "-38,10833333"
          altitude: "367.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A560
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-08-2015"
          estação.meteorológica: "A560"
          nome: "POMPEU"
          latitude: "-19,23249999"
          longitude: "-44,96416666"
          altitude: "705"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A703
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-09-2001"
          estação.meteorológica: "A703"
          nome: "PONTA PORA"
          latitude: "-22,5525"
          longitude: "-55,71638888"
          altitude: "668"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A937
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-01-2008"
          estação.meteorológica: "A937"
          nome: "PONTES E LACERDA"
          latitude: "-15,23444444"
          longitude: "-59,3461111"
          altitude: "272.53"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A005
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-06-2001"
          estação.meteorológica: "A005"
          nome: "PORANGATU"
          latitude: "-13,30944444"
          longitude: "-49,11749999"
          altitude: "365"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A801
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-09-2000"
          estação.meteorológica: "A801"
          nome: "PORTO ALEGRE - JARDIM BOTANICO"
          latitude: "-30,05361111"
          longitude: "-51,17472221"
          altitude: "41.18"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B807
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-12-2022"
          estação.meteorológica: "B807"
          nome: "PORTO ALEGRE- BELEM NOVO"
          latitude: "-30,1861111"
          longitude: "-51,17805554"
          altitude: "3.3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A245
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "06-04-2022"
          estação.meteorológica: "A245"
          nome: "PORTO DE MOZ"
          latitude: "-1,82194443"
          longitude: "-52,11166666"
          altitude: "19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A935
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-05-2008"
          estação.meteorológica: "A935"
          nome: "PORTO ESTRELA"
          latitude: "-15,32472221"
          longitude: "-57,22583332"
          altitude: "147.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A244
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-09-2008"
          estação.meteorológica: "A244"
          nome: "PORTO GRANDE"
          latitude: "0,69416666"
          longitude: "-51,40388888"
          altitude: "84.8"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A723
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-10-2006"
          estação.meteorológica: "A723"
          nome: "PORTO MURTINHO"
          latitude: "-21,70583333"
          longitude: "-57,88666666"
          altitude: "78.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A427
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "09-07-2008"
          estação.meteorológica: "A427"
          nome: "PORTO SEGURO"
          latitude: "-16,38888888"
          longitude: "-39,18249999"
          altitude: "86.36"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A925
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "10-07-2007"
          estação.meteorológica: "A925"
          nome: "PORTO VELHO"
          latitude: "-8,7936111"
          longitude: "-63,84583333"
          altitude: "86.7"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A136
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "28-10-2009"
          estação.meteorológica: "A136"
          nome: "PORTO WALTER"
          latitude: "-8,26722221"
          longitude: "-72,74777777"
          altitude: "205.35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A017
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-04-2007"
          estação.meteorológica: "A017"
          nome: "POSSE"
          latitude: "-14,08916666"
          longitude: "-46,36638888"
          altitude: "830"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A747
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-04-2008"
          estação.meteorológica: "A747"
          nome: "PRADOPOLIS"
          latitude: "-21,33833333"
          longitude: "-48,11388888"
          altitude: "544"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A218
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-11-2008"
          estação.meteorológica: "A218"
          nome: "PREGUICAS"
          latitude: "-2,59222221"
          longitude: "-42,7075"
          altitude: "4.62"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A126
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "18-04-2008"
          estação.meteorológica: "A126"
          nome: "PRESIDENTE FIGUEIREDO"
          latitude: "-2,05666666"
          longitude: "-60,02583332"
          altitude: "60.99"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A622
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-06-2008"
          estação.meteorológica: "A622"
          nome: "PRESIDENTE KENNEDY"
          latitude: "-21,10083333"
          longitude: "-41,03944444"
          altitude: "69.12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A707
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-02-2003"
          estação.meteorológica: "A707"
          nome: "PRESIDENTE PRUDENTE"
          latitude: "-22,11999999"
          longitude: "-51,40861111"
          altitude: "431.92"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A923
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-10-2017"
          estação.meteorológica: "A923"
          nome: "PRIMAVERA DO LESTE"
          latitude: "-15,57999999"
          longitude: "-54,3811111"
          altitude: "680"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A637
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-11-2022"
          estação.meteorológica: "A637"
          nome: "Paty do Alferes - Avelar"
          latitude: "-22,34722221"
          longitude: "-43,41777777"
          altitude: "508"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A831
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-10-2007"
          estação.meteorológica: "A831"
          nome: "QUARAI"
          latitude: "-30,3686111"
          longitude: "-56,43722221"
          altitude: "113.05"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A436
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "22-05-2008"
          estação.meteorológica: "A436"
          nome: "QUEIMADAS"
          latitude: "-10,98472221"
          longitude: "-39,61694443"
          altitude: "310.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A916
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "17-07-2007"
          estação.meteorológica: "A916"
          nome: "QUERENCIA"
          latitude: "-12,60305555"
          longitude: "-52,1625"
          altitude: "355"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A369
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "19-03-2018"
          estação.meteorológica: "A369"
          nome: "QUIXADA"
          latitude: "-4,97888888"
          longitude: "-39,05722222"
          altitude: "193"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A325
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-07-2007"
          estação.meteorológica: "A325"
          nome: "QUIXERAMOBIM"
          latitude: "-5,17444443"
          longitude: "-39,28944444"
          altitude: "221.04"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A718
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-08-2006"
          estação.meteorológica: "A718"
          nome: "RANCHARIA"
          latitude: "-22,37277777"
          longitude: "-50,97472221"
          altitude: "398.75"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A870
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-05-2016"
          estação.meteorológica: "A870"
          nome: "RANCHO QUEIMADO"
          latitude: "-27,6786111"
          longitude: "-49,04194444"
          altitude: "881"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A254
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-2019"
          estação.meteorológica: "A254"
          nome: "REDENCAO"
          latitude: "-8,04333333"
          longitude: "-50,00694444"
          altitude: "199"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A766
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-02-2017"
          estação.meteorológica: "A766"
          nome: "REGISTRO"
          latitude: "-24,53305554"
          longitude: "-47,86416666"
          altitude: "35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A423
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-03-2008"
          estação.meteorológica: "A423"
          nome: "REMANSO"
          latitude: "-9,62555554"
          longitude: "-42,07722221"
          altitude: "397.4"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A609
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-09-2006"
          estação.meteorológica: "A609"
          nome: "RESENDE"
          latitude: "-22,45138888"
          longitude: "-44,44499999"
          altitude: "438.83"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A458
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-09-2018"
          estação.meteorológica: "A458"
          nome: "RIBEIRA DO AMPARO"
          latitude: "-11,05861111"
          longitude: "-38,44416666"
          altitude: "182"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A104
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-2008"
          estação.meteorológica: "A104"
          nome: "RIO BRANCO"
          latitude: "-9,95920402"
          longitude: "-67,86898266"
          altitude: "163"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A743
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-06-2008"
          estação.meteorológica: "A743"
          nome: "RIO BRILHANTE"
          latitude: "-21,77499999"
          longitude: "-54,52805554"
          altitude: "324.31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A626
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-06-2016"
          estação.meteorológica: "A626"
          nome: "RIO CLARO"
          latitude: "-22,653579"
          longitude: "-44,040916"
          altitude: "516"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A652
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-05-2007"
          estação.meteorológica: "A652"
          nome: "RIO DE JANEIRO - FORTE DE COPACABANA"
          latitude: "-22,98833333"
          longitude: "-43,19055555"
          altitude: "25.59"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A636
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-08-2017"
          estação.meteorológica: "A636"
          nome: "RIO DE JANEIRO - JACAREPAGUA"
          latitude: "-22,93999999"
          longitude: "-43,40277777"
          altitude: "20"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A621
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-04-2007"
          estação.meteorológica: "A621"
          nome: "RIO DE JANEIRO - VILA MILITAR"
          latitude: "-22,86138888"
          longitude: "-43,41138888"
          altitude: "30.43"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A602
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro.Capital"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-11-2002"
          estação.meteorológica: "A602"
          nome: "RIO DE JANEIRO - MARAMBAIA"
          latitude: "-23,05027777"
          longitude: "-43,59555555"
          altitude: "12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A861
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-03-2008"
          estação.meteorológica: "A861"
          nome: "RIO DO CAMPO"
          latitude: "-26,93749999"
          longitude: "-50,14555555"
          altitude: "591.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A802
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-11-2001"
          estação.meteorológica: "A802"
          nome: "RIO GRANDE"
          latitude: "-32,07888888"
          longitude: "-52,16777777"
          altitude: "4.92"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A862
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-03-2008"
          estação.meteorológica: "A862"
          nome: "RIO NEGRINHO"
          latitude: "-26,2486111"
          longitude: "-49,57416666"
          altitude: "856"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A551
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-11-2007"
          estação.meteorológica: "A551"
          nome: "RIO PARDO DE MINAS"
          latitude: "-15,72305554"
          longitude: "-42,43583333"
          altitude: "850.06"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A050
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-08-2016"
          estação.meteorológica: "A050"
          nome: "RIO SONO"
          latitude: "-9,793363"
          longitude: "-47,132732"
          altitude: "291"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A125
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-06-2008"
          estação.meteorológica: "A125"
          nome: "RIO URUBU"
          latitude: "-2,6336111"
          longitude: "-59,60055555"
          altitude: "112.84"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A025
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-05-2007"
          estação.meteorológica: "A025"
          nome: "RIO VERDE"
          latitude: "-17,78527777"
          longitude: "-50,965"
          altitude: "780.11"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B819
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-08-2025"
          estação.meteorológica: "B819"
          nome: "ROLANTE"
          latitude: "-29,65583333"
          longitude: "-50,61805554"
          altitude: "69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A214
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-04-2008"
          estação.meteorológica: "A214"
          nome: "RONDON DO PARA"
          latitude: "-4,82749999"
          longitude: "-48,1736111"
          altitude: "203"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A907
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-11-2003"
          estação.meteorológica: "A907"
          nome: "RONDONOPOLIS"
          latitude: "-16,4625"
          longitude: "-54,58027777"
          altitude: "289.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A944
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-05-2019"
          estação.meteorológica: "A944"
          nome: "ROSARIO OESTE"
          latitude: "-14,82888888"
          longitude: "-56,44194444"
          altitude: "195"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A134
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-08-2011"
          estação.meteorológica: "A134"
          nome: "S, G. DA CACHOEIRA"
          latitude: "-0,12527777"
          longitude: "-67,06111111"
          altitude: "79.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A903
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-02-2003"
          estação.meteorológica: "A903"
          nome: "S,J. DO RIO CLARO"
          latitude: "-13,45388888"
          longitude: "-56,67722221"
          altitude: "339.59"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A525
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-08-2006"
          estação.meteorológica: "A525"
          nome: "SACRAMENTO"
          latitude: "-19,87527777"
          longitude: "-47,43416666"
          altitude: "913.12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A370
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-09-2017"
          estação.meteorológica: "A370"
          nome: "SALGUEIRO"
          latitude: "-8,05805555"
          longitude: "-39,0961111"
          altitude: "447"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A552
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-09-2007"
          estação.meteorológica: "A552"
          nome: "SALINAS"
          latitude: "-16,16027777"
          longitude: "-42,31027777"
          altitude: "487.14"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A215
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-06-2008"
          estação.meteorológica: "A215"
          nome: "SALINOPOLIS"
          latitude: "-0,61888888"
          longitude: "-47,35666666"
          altitude: "23.18"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A936
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-01-2008"
          estação.meteorológica: "A936"
          nome: "SALTO DO CEU"
          latitude: "-15,12472221"
          longitude: "-58,12722221"
          altitude: "300.83"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A401
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-05-2000"
          estação.meteorológica: "A401"
          nome: "SALVADOR"
          latitude: "-13,00555555"
          longitude: "-38,50583333"
          altitude: "47.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A456
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-03-2018"
          estação.meteorológica: "A456"
          nome: "SALVADOR (RADIO FAROL)"
          latitude: "-12,80833333"
          longitude: "-38,49583333"
          altitude: "31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A367
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RN"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-08-2010"
          estação.meteorológica: "A367"
          nome: "SANTA CRUZ"
          latitude: "-6,22805554"
          longitude: "-36,02666666"
          altitude: "227.49"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A048
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-07-2016"
          estação.meteorológica: "A048"
          nome: "SANTA FE DO ARAGUAIA"
          latitude: "-7,124191"
          longitude: "-48,781267"
          altitude: "171"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A803
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-11-2001"
          estação.meteorológica: "A803"
          nome: "SANTA MARIA"
          latitude: "-29,72499999"
          longitude: "-53,72055554"
          altitude: "103.1"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A256
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-12-2020"
          estação.meteorológica: "A256"
          nome: "SANTA MARIA DAS BARREIRAS"
          latitude: "-8,72972221"
          longitude: "-49,85638888"
          altitude: "165"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A630
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-10-2018"
          estação.meteorológica: "A630"
          nome: "SANTA MARIA MADALENA"
          latitude: "-21,95055555"
          longitude: "-42,01027777"
          altitude: "586"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A415
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-05-2007"
          estação.meteorológica: "A415"
          nome: "SANTA RITA DE CASSIA"
          latitude: "-11,00333333"
          longitude: "-44,53638888"
          altitude: "450"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A810
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "14-11-2006"
          estação.meteorológica: "A810"
          nome: "SANTA ROSA"
          latitude: "-27,89055555"
          longitude: "-54,47999999"
          altitude: "272.84"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A052
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "TO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-08-2015"
          estação.meteorológica: "A052"
          nome: "SANTA ROSA DO TOCANTINS"
          latitude: "-11,42888888"
          longitude: "-48,18499999"
          altitude: "306"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A613
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-08-2007"
          estação.meteorológica: "A613"
          nome: "SANTA TERESA"
          latitude: "-19,98833333"
          longitude: "-40,57944443"
          altitude: "975.92"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A233
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-05-2008"
          estação.meteorológica: "A233"
          nome: "SANTANA DO ARAGUAIA"
          latitude: "-9,34055555"
          longitude: "-50,35027777"
          altitude: "154"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A804
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "21-11-2001"
          estação.meteorológica: "A804"
          nome: "SANTANA DO LIVRAMENTO"
          latitude: "-30,75055555"
          longitude: "-55,40138888"
          altitude: "196"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A250
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "01-09-2015"
          estação.meteorológica: "A250"
          nome: "SANTAREM"
          latitude: "-2,5025"
          longitude: "-54,72027777"
          altitude: "137"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A833
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-02-2009"
          estação.meteorológica: "A833"
          nome: "SANTIAGO"
          latitude: "-29,191599"
          longitude: "-54,885653"
          altitude: "390.03"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A931
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-05-2008"
          estação.meteorológica: "A931"
          nome: "SANTO ANTONIO DO LESTE"
          latitude: "-14,92499999"
          longitude: "-53,88444444"
          altitude: "662"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A805
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "04-12-2001"
          estação.meteorológica: "A805"
          nome: "SANTO AUGUSTO"
          latitude: "-27,85444444"
          longitude: "-53,7911111"
          altitude: "489.67"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A830
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-07-2007"
          estação.meteorológica: "A830"
          nome: "SAO BORJA"
          latitude: "-28,65"
          longitude: "-56,01638888"
          altitude: "81.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A711
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "03-09-2006"
          estação.meteorológica: "A711"
          nome: "SAO CARLOS"
          latitude: "-21,98027777"
          longitude: "-47,88388888"
          altitude: "859.29"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A216
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-11-2016"
          estação.meteorológica: "A216"
          nome: "SAO FELIX DO XINGU"
          latitude: "-6,63972221"
          longitude: "-51,95694444"
          altitude: "211"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B820
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-08-2025"
          estação.meteorológica: "B820"
          nome: "SAO FRANCISCO DE PAULA"
          latitude: "-29,44222221"
          longitude: "-50,56027777"
          altitude: "886"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A832
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-07-2007"
          estação.meteorológica: "A832"
          nome: "SAO GABRIEL"
          latitude: "-30,34138888"
          longitude: "-54,31083333"
          altitude: "114.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A732
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-12-2006"
          estação.meteorológica: "A732"
          nome: "SAO GABRIEL DO OESTE"
          latitude: "-19,42027777"
          longitude: "-54,55305555"
          altitude: "646"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A333
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PB"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-11-2007"
          estação.meteorológica: "A333"
          nome: "SAO GONCALO"
          latitude: "-6,83583333"
          longitude: "-38,31166666"
          altitude: "237.04"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A514
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "08-06-2006"
          estação.meteorológica: "A514"
          nome: "SAO JOAO DEL REI"
          latitude: "-21,10638888"
          longitude: "-44,25083333"
          altitude: "929.88"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A331
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "25-08-2007"
          estação.meteorológica: "A331"
          nome: "SAO JOAO DO PIAUI"
          latitude: "-8,36444444"
          longitude: "-42,2525"
          altitude: "231"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A815
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-04-2008"
          estação.meteorológica: "A815"
          nome: "SAO JOAQUIM"
          latitude: "-28,27555554"
          longitude: "-49,93472221"
          altitude: "1400.06"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A942
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "18-02-2019"
          estação.meteorológica: "A942"
          nome: "SAO JOSE DO XINGU"
          latitude: "-10,48416666"
          longitude: "-52,37249999"
          altitude: "300"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A829
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-10-2006"
          estação.meteorológica: "A829"
          nome: "SAO JOSE DOS AUSENTES"
          latitude: "-28,7486111"
          longitude: "-50,05777777"
          altitude: "1228.59"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A203
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-01-2003"
          estação.meteorológica: "A203"
          nome: "SAO LUIS"
          latitude: "-2,52666666"
          longitude: "-44,21361111"
          altitude: "54.8"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A356
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AL"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "07-09-2008"
          estação.meteorológica: "A356"
          nome: "SAO LUIS DO QUITUNDE"
          latitude: "-9,28749999"
          longitude: "-35,56583333"
          altitude: "13.69"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A740
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-10-2007"
          estação.meteorológica: "A740"
          nome: "SAO LUIZ DO PARAITINGA"
          latitude: "-23,22833332"
          longitude: "-45,41694443"
          altitude: "874"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A852
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-07-2007"
          estação.meteorológica: "A852"
          nome: "SAO LUIZ GONZAGA"
          latitude: "-28,41722221"
          longitude: "-54,9625"
          altitude: "245.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A616
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-10-2006"
          estação.meteorológica: "A616"
          nome: "SAO MATEUS"
          latitude: "-18,6761111"
          longitude: "-39,86416666"
          altitude: "28.66"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A874
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "16-04-2011"
          estação.meteorológica: "A874"
          nome: "SAO MATEUS DO SUL"
          latitude: "-25,83555555"
          longitude: "-50,36888888"
          altitude: "780.21"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A715
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-08-2006"
          estação.meteorológica: "A715"
          nome: "SAO MIGUEL ARCANJO"
          latitude: "-23,89083333"
          longitude: "-47,99916666"
          altitude: "710"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A031
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-06-2017"
          estação.meteorológica: "A031"
          nome: "SAO MIGUEL DO ARAGUAIA"
          latitude: "-12,82055554"
          longitude: "-50,33583333"
          altitude: "210"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A857
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "11-03-2008"
          estação.meteorológica: "A857"
          nome: "SAO MIGUEL DO OESTE"
          latitude: "-26,78638888"
          longitude: "-53,51416666"
          altitude: "647"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A771
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-03-2018"
          estação.meteorológica: "A771"
          nome: "SAO PAULO - INTERLAGOS"
          latitude: "-23,72444443"
          longitude: "-46,67749999"
          altitude: "771"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A701
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-07-2006"
          estação.meteorológica: "A701"
          nome: "SAO PAULO - MIRANTE"
          latitude: "-23,4962888"
          longitude: "-46,6200666"
          altitude: "785.64"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A345
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "26-02-2008"
          estação.meteorológica: "A345"
          nome: "SAO RAIMUNDO NONATO"
          latitude: "-9,03305554"
          longitude: "-42,70111111"
          altitude: "385"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A547
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-06-2007"
          estação.meteorológica: "A547"
          nome: "SAO ROMAO"
          latitude: "-16,36277777"
          longitude: "-45,12388888"
          altitude: "490.29"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A561
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-08-2015"
          estação.meteorológica: "A561"
          nome: "SAO SEBASTIAO DO PARAISO"
          latitude: "-20,91"
          longitude: "-47,11416666"
          altitude: "845"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A011
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-07-2006"
          estação.meteorológica: "A011"
          nome: "SAO SIMAO"
          latitude: "-18,96916666"
          longitude: "-50,63333333"
          altitude: "492.45"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A770
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-07-2019"
          estação.meteorológica: "A770"
          nome: "SAO SIMAO"
          latitude: "-21,46111111"
          longitude: "-47,57944443"
          altitude: "620"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A889
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "05-04-2016"
          estação.meteorológica: "A889"
          nome: "SAO VICENTE DO SUL"
          latitude: "-29,70222222"
          longitude: "-54,69444444"
          altitude: "134"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A911
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-10-2017"
          estação.meteorológica: "A911"
          nome: "SAPEZAL"
          latitude: "-13,30388888"
          longitude: "-58,76333333"
          altitude: "105"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B809
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-04-2025"
          estação.meteorológica: "B809"
          nome: "SAPUCAIA DO SUL"
          latitude: "-29,81388888"
          longitude: "-51,15666666"
          altitude: "23"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A667
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "01-09-2015"
          estação.meteorológica: "A667"
          nome: "SAQUAREMA - SAMPAIO CORREIA"
          latitude: "-22,8711111"
          longitude: "-42,60888888"
          altitude: "26"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A428
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-03-2008"
          estação.meteorológica: "A428"
          nome: "SENHOR DO BONFIM"
          latitude: "-10,44305555"
          longitude: "-40,14833333"
          altitude: "532.09"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A894
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-03-2016"
          estação.meteorológica: "A894"
          nome: "SERAFINA CORREA"
          latitude: "-28,70472222"
          longitude: "-51,87083332"
          altitude: "485.29"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A601
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "23-05-2000"
          estação.meteorológica: "A601"
          nome: "SEROPEDICA-ECOLOGIA AGRICOLA"
          latitude: "-22,75777777"
          longitude: "-43,68472221"
          altitude: "35"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A522
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "20-08-2006"
          estação.meteorológica: "A522"
          nome: "SERRA DOS AIMORES"
          latitude: "-17,79888888"
          longitude: "-40,25"
          altitude: "211.97"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A230
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "02-09-2008"
          estação.meteorológica: "A230"
          nome: "SERRA DOS CARAJAS"
          latitude: "-6,07749999"
          longitude: "-50,14222221"
          altitude: "707"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A943
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "28-03-2019"
          estação.meteorológica: "A943"
          nome: "SERRA NOVA DOURADA"
          latitude: "-11,98777777"
          longitude: "-51,4261111"
          altitude: "441"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A350
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-07-2008"
          estação.meteorológica: "A350"
          nome: "SERRA TALHADA"
          latitude: "-7,95416666"
          longitude: "-38,29499999"
          altitude: "499.02"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A441
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-05-2008"
          estação.meteorológica: "A441"
          nome: "SERRINHA"
          latitude: "-11,66472222"
          longitude: "-39,02305554"
          altitude: "337.79"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.B811
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-08-2025"
          estação.meteorológica: "B811"
          nome: "SERTAO SANTANA"
          latitude: "-30,49416666"
          longitude: "-51,66333333"
          altitude: "116"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A569
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-06-2016"
          estação.meteorológica: "A569"
          nome: "SETE LAGOAS"
          latitude: "-19,45527777"
          longitude: "-44,17333332"
          altitude: "719"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A751
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-06-2008"
          estação.meteorológica: "A751"
          nome: "SETE QUEDAS"
          latitude: "-23,96694443"
          longitude: "-55,02416666"
          altitude: "398.4"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A754
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-09-2008"
          estação.meteorológica: "A754"
          nome: "SIDROLANDIA"
          latitude: "-20,98166666"
          longitude: "-54,97194443"
          altitude: "471.43"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A659
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "27-08-2015"
          estação.meteorológica: "A659"
          nome: "SILVA JARDIM"
          latitude: "-22,64583333"
          longitude: "-42,41555555"
          altitude: "19"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A037
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "GO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-10-2010"
          estação.meteorológica: "A037"
          nome: "SILVANIA"
          latitude: "-16,67972221"
          longitude: "-48,61805554"
          altitude: "952"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A917
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-10-2006"
          estação.meteorológica: "A917"
          nome: "SINOP"
          latitude: "-11,98222221"
          longitude: "-55,56611111"
          altitude: "366.57"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A306
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "11-02-2003"
          estação.meteorológica: "A306"
          nome: "SOBRAL"
          latitude: "-3,74805555"
          longitude: "-40,34583333"
          altitude: "92.07"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A837
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-02-2008"
          estação.meteorológica: "A837"
          nome: "SOLEDADE"
          latitude: "-28,859211"
          longitude: "-52,542387"
          altitude: "660.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A761
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-11-2012"
          estação.meteorológica: "A761"
          nome: "SONORA"
          latitude: "-17,63527777"
          longitude: "-54,76055555"
          altitude: "495.25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A904
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-12-2002"
          estação.meteorológica: "A904"
          nome: "SORRISO"
          latitude: "-12,555"
          longitude: "-55,72277777"
          altitude: "379.31"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A227
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "26-04-2008"
          estação.meteorológica: "A227"
          nome: "SOURE"
          latitude: "-0,72777777"
          longitude: "-48,51583333"
          altitude: "12.54"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A328
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "08-03-2008"
          estação.meteorológica: "A328"
          nome: "SURUBIM"
          latitude: "-7,83972221"
          longitude: "-35,80111111"
          altitude: "421.44"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A899
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-03-2008"
          estação.meteorológica: "A899"
          nome: "Santa Vitoria do Palmar - Barra do Chui"
          latitude: "-33,74222221"
          longitude: "-53,37222221"
          altitude: "7.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A902
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "10-12-2002"
          estação.meteorológica: "A902"
          nome: "TANGARA DA SERRA"
          latitude: "-14,65"
          longitude: "-57,43166666"
          altitude: "440.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A324
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "11-07-2007"
          estação.meteorológica: "A324"
          nome: "TAUA"
          latitude: "-6,01749999"
          longitude: "-40,28138888"
          altitude: "410.87"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A728
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "19-12-2006"
          estação.meteorológica: "A728"
          nome: "TAUBATE"
          latitude: "-23,04166666"
          longitude: "-45,52083332"
          altitude: "582.26"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A527
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-08-2006"
          estação.meteorológica: "A527"
          nome: "TEOFILO OTONI"
          latitude: "-17,89277777"
          longitude: "-41,51555555"
          altitude: "467.17"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A312
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "23-11-2004"
          estação.meteorológica: "A312"
          nome: "TERESINA"
          latitude: "-5,03472221"
          longitude: "-42,80138888"
          altitude: "75.23"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A618
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-10-2006"
          estação.meteorológica: "A618"
          nome: "TERESOPOLIS-PARQUE NACIONAL"
          latitude: "-22,4486111"
          longitude: "-42,98694444"
          altitude: "981"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A882
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "03-10-2012"
          estação.meteorológica: "A882"
          nome: "TEUTONIA"
          latitude: "-29,44916666"
          longitude: "-51,82333332"
          altitude: "81"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A368
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "CE"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "14-03-2018"
          estação.meteorológica: "A368"
          nome: "TIANGUA"
          latitude: "-3,73222221"
          longitude: "-41,01194444"
          altitude: "756"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A511
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "21-02-2006"
          estação.meteorológica: "A511"
          nome: "TIMOTEO"
          latitude: "-19,57388888"
          longitude: "-42,62249999"
          altitude: "493.42"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A213
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "13-10-2007"
          estação.meteorológica: "A213"
          nome: "TOME ACU"
          latitude: "-2,59249999"
          longitude: "-48,36055555"
          altitude: "42.95"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A704
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "02-09-2001"
          estação.meteorológica: "A704"
          nome: "TRES LAGOAS"
          latitude: "-20,79499999"
          longitude: "-51,71333333"
          altitude: "328.94"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A528
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "24-08-2006"
          estação.meteorológica: "A528"
          nome: "TRES MARIAS"
          latitude: "-18,20083333"
          longitude: "-45,45972222"
          altitude: "931.01"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A625
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "07-06-2016"
          estação.meteorológica: "A625"
          nome: "TRES RIOS"
          latitude: "-22,09833333"
          longitude: "-43,20833333"
          altitude: "295"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A234
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-07-2008"
          estação.meteorológica: "A234"
          nome: "TUCUMA"
          latitude: "-6,74333333"
          longitude: "-51,14194444"
          altitude: "320.93"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A229
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "29-02-2008"
          estação.meteorológica: "A229"
          nome: "TUCURUI"
          latitude: "-3,82277777"
          longitude: "-49,67499999"
          altitude: "137.94"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A768
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "11-05-2017"
          estação.meteorológica: "A768"
          nome: "TUPA"
          latitude: "-21,92722221"
          longitude: "-50,49027777"
          altitude: "498"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A886
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-08-2016"
          estação.meteorológica: "A886"
          nome: "TUPANCIRETA"
          latitude: "-29,08944444"
          longitude: "-53,82666666"
          altitude: "462"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A219
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-06-2008"
          estação.meteorológica: "A219"
          nome: "TURIACU"
          latitude: "-1,66111111"
          longitude: "-45,37249999"
          altitude: "35.86"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A568
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "18-05-2017"
          estação.meteorológica: "A568"
          nome: "UBERABA"
          latitude: "-19,71"
          longitude: "-47,96194444"
          altitude: "778"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A507
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-12-2002"
          estação.meteorológica: "A507"
          nome: "UBERLANDIA"
          latitude: "-18,91694443"
          longitude: "-48,25555555"
          altitude: "874.77"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A437
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "24-06-2008"
          estação.meteorológica: "A437"
          nome: "UNA"
          latitude: "-15,28027777"
          longitude: "-39,09138888"
          altitude: "74.08"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A542
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "15-06-2007"
          estação.meteorológica: "A542"
          nome: "UNAI"
          latitude: "-16,55416666"
          longitude: "-46,88194443"
          altitude: "640.85"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A124
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "AM"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "16-04-2008"
          estação.meteorológica: "A124"
          nome: "URUCARA"
          latitude: "-2,53472221"
          longitude: "-57,75805555"
          altitude: "18.49"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A346
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "05-03-2008"
          estação.meteorológica: "A346"
          nome: "URUCUI"
          latitude: "-7,44138888"
          longitude: "-44,34499999"
          altitude: "398.83"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A809
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "27-09-2006"
          estação.meteorológica: "A809"
          nome: "URUGUAIANA"
          latitude: "-29,83999999"
          longitude: "-57,08194443"
          altitude: "74.29"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A814
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "28-05-2008"
          estação.meteorológica: "A814"
          nome: "URUSSANGA"
          latitude: "-28,53249999"
          longitude: "-49,31527777"
          altitude: "40.56"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A880
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RS"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-04-2008"
          estação.meteorológica: "A880"
          nome: "VACARIA"
          latitude: "-28,51361111"
          longitude: "-50,88277777"
          altitude: "969.89"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A611
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RJ"
          é.dentro.de: "Rio.de.Janeiro"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "26-09-2006"
          estação.meteorológica: "A611"
          nome: "VALENCA"
          latitude: "-22,35805555"
          longitude: "-43,69555555"
          altitude: "370"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A444
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "28-06-2009"
          estação.meteorológica: "A444"
          nome: "VALENCA"
          latitude: "-13,3436111"
          longitude: "-39,12666666"
          altitude: "93.12"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A363
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PI"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-04-2009"
          estação.meteorológica: "A363"
          nome: "VALENCA DO PIAUI"
          latitude: "-6,4236111"
          longitude: "-41,74888888"
          altitude: "372"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A734
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SP"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "29-08-2007"
          estação.meteorológica: "A734"
          nome: "VALPARAISO"
          latitude: "-21,31916666"
          longitude: "-50,93027777"
          altitude: "381.9"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A515
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "12-07-2006"
          estação.meteorológica: "A515"
          nome: "VARGINHA"
          latitude: "-21,56638888"
          longitude: "-45,40416666"
          altitude: "949.78"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A633
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "09-02-2017"
          estação.meteorológica: "A633"
          nome: "VENDA NOVA DO IMIGRANTE"
          latitude: "-20,38555555"
          longitude: "-41,18999999"
          altitude: "722"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A872
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PR"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-04-2011"
          estação.meteorológica: "A872"
          nome: "VENTANIA"
          latitude: "-24,28027777"
          longitude: "-50,21027777"
          altitude: "1093.41"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A510
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MG"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-09-2005"
          estação.meteorológica: "A510"
          nome: "VICOSA"
          latitude: "-20,7625"
          longitude: "-42,86388888"
          altitude: "697.64"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A922
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MT"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Pane"
          data.de.abertura: "30-11-2006"
          estação.meteorológica: "A922"
          nome: "VILA BELA DA SANTISSIMA TRINDADE"
          latitude: "-15,06277777"
          longitude: "-59,87305554"
          altitude: "213"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A634
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-02-2017"
          estação.meteorológica: "A634"
          nome: "VILA VELHA"
          latitude: "-20,46694443"
          longitude: "-40,40388888"
          altitude: "25"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A938
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "RO"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "25-08-2008"
          estação.meteorológica: "A938"
          nome: "VILHENA"
          latitude: "-12,73499999"
          longitude: "-60,15777777"
          altitude: "583.3"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A612
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "ES"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "30-10-2006"
          estação.meteorológica: "A612"
          nome: "VITORIA"
          latitude: "-20,27083332"
          longitude: "-40,30583333"
          altitude: "9"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A414
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "BA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "31-05-2007"
          estação.meteorológica: "A414"
          nome: "VITORIA DA CONQUISTA"
          latitude: "-14,88638888"
          longitude: "-40,80138888"
          altitude: "879.38"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A858
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "SC"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "14-03-2008"
          estação.meteorológica: "A858"
          nome: "XANXERE"
          latitude: "-26,9386111"
          longitude: "-52,39805555"
          altitude: "878.74"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A247
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "PA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "10-09-2016"
          estação.meteorológica: "A247"
          nome: "XINGUARA"
          latitude: "-7,11055555"
          longitude: "-49,9261111"
          altitude: "245"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

    - Indivíduo:
        nome: EMA.A255
        classe: Estação.Meteorológica.Automática
        Fatos:
          é.dentro.de: "MA"
          descrição: "Estação meteorológica automática."
          tema: "Brasil"
          subtema: "Estações Meteorológicas"
          situação: "Operante"
          data.de.abertura: "17-09-2019"
          estação.meteorológica: "A255"
          nome: "ZE DOCA"
          latitude: "-3,26916666"
          longitude: "-45,65111111"
          altitude: "45.5"
          categoria.revit: "[ OST_SpecialityEquipment ]"
          classe.ifc: "[ IfcFlowInstrument ]"
          código.abnt: "[ 3E.50.20.22 : 4U.62.18 ]"

---
