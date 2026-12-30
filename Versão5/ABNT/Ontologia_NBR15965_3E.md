---
type: NBR15965_3E
título: Arquivo de consulta do tema NBR15965_3E
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:18:00
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:58:53"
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

    - Classe: NBR.E.Terrapleno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Terrapleno"
        es: "Elementos del terraplén"
        en: "Embankment Elements"
      Códigos:
        código.abnt: "[ 3E.02 ]"

    - Classe: NBR.E.Muro.Contenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Muro.Contenção"
        es: "Elementos de muro. Retención"
        en: "Wall Elements.Retaining"
      Códigos:
        código.abnt: "[ 3E.02.04 ]"

    - Classe: NBR.E.Contenção.Solo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Contenção.Solo"
        es: "Elementos de contención. Suelo"
        en: "Containment Elements.Soil"
      Códigos:
        código.abnt: "[ 3E.02.04.02.08 ]"

    - Classe: NBR.E.Aterro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Aterro"
        es: "Elementos del vertedero"
        en: "Landfill Elements"
      Códigos:
        código.abnt: "[ 3E.02.06.06 ]"

    - Classe: NBR.E.Delimitação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Delimitação"
        es: "Elementos de frontera"
        en: "Boundary Elements"
      Códigos:
        código.abnt: "[ 3E.02.08.04.10 ]"

    - Classe: NBR.E.Plantio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Plantio"
        es: "Elementos de plantación"
        en: "Planting Elements"
      Códigos:
        código.abnt: "[ 3E.02.10.06 ]"

    - Classe: NBR.E.Canteiro.Obra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Canteiro.Obra"
        es: "Elementos de la construcción Site.Work"
        en: "Elements of Construction Site.Work"
      Códigos:
        código.abnt: "[ 3E.02.12.10 ]"

    - Classe: NBR.E.Drenagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Drenagem"
        es: "Elementos de drenaje"
        en: "Drainage Elements"
      Códigos:
        código.abnt: "[ 3E.04.10.02 ]"

    - Classe: NBR.E.Pavimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Pavimentação"
        es: "Elementos de pavimentación"
        en: "Paving Elements"
      Códigos:
        código.abnt: "[ 3E.06.12.04 ]"

    - Classe: NBR.E.Circulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Circulação"
        es: "Elementos de circulación"
        en: "Circulation Elements"
      Códigos:
        código.abnt: "[ 3E.08.06 ]"

    - Classe: NBR.E.Sinalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Sinalização"
        es: "Elementos de señalización"
        en: "Signaling Elements"
      Códigos:
        código.abnt: "[ 3E.08.08 ]"

    - Classe: NBR.E.Fundação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Fundação"
        es: "Elementos fundacionales"
        en: "Foundation Elements"
      Códigos:
        código.abnt: "[ 3E.10 ]"

    - Classe: NBR.E.Estrutura.Forma.Ativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Estrutura.Forma.Ativa"
        es: "Estructura.Forma.Elementos activos"
        en: "Structure.Form.Active Elements"
      Códigos:
        código.abnt: "[ 3E.12 ]"

    - Classe: NBR.E.Estrutura.Vetor.Ativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Estrutura.Vetor.Ativo"
        es: "Elementos de estructura.vector.activo"
        en: "Structure Elements.Vector.Active"
      Códigos:
        código.abnt: "[ 3E.12.04 ]"

    - Classe: NBR.E.Estrutura.Seção.Ativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Estrutura.Seção.Ativa"
        es: "Estructura: Elementos.Sección.Activo"
        en: "Structure Elements.Section.Active"
      Códigos:
        código.abnt: "[ 3E.12.06 ]"

    - Classe: NBR.E.Estrutura.Superfície.Ativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Estrutura.Superfície.Ativa"
        es: "Estructura: Elementos.Superficie.Activo"
        en: "Structure Elements.Surface.Active"
      Códigos:
        código.abnt: "[ 3E.12.08 ]"

    - Classe: NBR.E.Estrutura.Altura.Ativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Estrutura.Altura.Ativa"
        es: "Elementos estructurales. Altura. Activo"
        en: "Structural Elements.Height.Active"
      Códigos:
        código.abnt: "[ 3E.12.10 ]"

    - Classe: NBR.E.Acoplamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Acoplamento"
        es: "Elementos de acoplamiento"
        en: "Coupling Elements"
      Códigos:
        código.abnt: "[ 3E.12.12 ]"

    - Classe: NBR.E.Vedação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Vedação"
        es: "Elementos de sellado"
        en: "Sealing Elements"
      Códigos:
        código.abnt: "[ 3E.14 ]"

    - Classe: NBR.E.Acabamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Acabamento"
        es: "Elementos de acabado"
        en: "Finishing Elements"
      Códigos:
        código.abnt: "[ 3E.16 ]"

    - Classe: NBR.E.Impermeabilização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Impermeabilização"
        es: "Elementos impermeabilizantes"
        en: "Waterproofing Elements"
      Códigos:
        código.abnt: "[ 3E.18 ]"

    - Classe: NBR.E.Abertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Abertura"
        es: "Elementos iniciales"
        en: "Opening Elements"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: NBR.E.Acústico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Acústico"
        es: "Elementos acústicos"
        en: "Acoustic Elements"
      Códigos:
        código.abnt: "[ 3E.22 ]"

    - Classe: NBR.E.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Elétrica"
        es: "Elementos eléctricos"
        en: "Electrical Elements"
      Códigos:
        código.abnt: "[ 3E.24 ]"

    - Classe: NBR.E.Circuito.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Circuito.Elétrica"
        es: "Elementos de circuito eléctrico"
        en: "Electrical Circuit Elements"
      Códigos:
        código.abnt: "[ 3E.26.12 ]"

    - Classe: NBR.E.Condutor.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Condutor.Elétrica"
        es: "Elementos conductores eléctricos"
        en: "Electrical Conductor Elements"
      Códigos:
        código.abnt: "[ 3E.26.20 ]"

    - Classe: NBR.E.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Iluminação"
        es: "Elementos de iluminación"
        en: "Lighting Elements"
      Códigos:
        código.abnt: "[ 3E.28 ]"

    - Classe: NBR.E.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Ventilação"
        es: "Elementos de ventilación"
        en: "Ventilation Elements"
      Códigos:
        código.abnt: "[ 3E.30 ]"

    - Classe: NBR.E.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Telecom"
        es: "Elementos de telecomunicaciones"
        en: "Telecom Elements"
      Códigos:
        código.abnt: "[ 3E.32 ]"

    - Classe: NBR.E.Abastecimento.Água
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Abastecimento.Água"
        es: "Suministra elementos. Agua"
        en: "Supply Elements.Water"
      Códigos:
        código.abnt: "[ 3E.36 ]"

    - Classe: NBR.E.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Pluvial"
        es: "Elementos pluviales"
        en: "Pluvial Elements"
      Códigos:
        código.abnt: "[ 3E.40 ]"

    - Classe: NBR.E.Instalação.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Instalação.Sanitária"
        es: "Elementos de instalación. Sanitario"
        en: "Installation Elements.Sanitary"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: NBR.E.Esgotamento.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Esgotamento.Sanitário"
        es: "Elementos de aguas residuales. Sanitario"
        en: "Sewage Elements.Sanitary"
      Códigos:
        código.abnt: "[ 3E.42.16 ]"

    - Classe: NBR.E.Avac
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Avac"
        es: "Elementos de Avac"
        en: "Elements of Avac"
      Códigos:
        código.abnt: "[ 3E.50 ]"

    - Classe: NBR.E.Avac.Torres
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Avac.Torres"
        es: "Elementos de Turret Vac"
        en: "Elements of Turret Vac"
      Códigos:
        código.abnt: "[ 3E.50.12 ]"

    - Classe: NBR.E.Avac.Compacta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Avac.Compacta"
        es: "Elementos compactos de climatización"
        en: "Compact HVAC Elements"
      Códigos:
        código.abnt: "[ 3E.50.16 ]"

    - Classe: NBR.E.Avac.Expansão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Avac.Expansão"
        es: "Elementos de Vac. Expansion"
        en: "Elements of Vac.Expansion"
      Códigos:
        código.abnt: "[ 3E.50.18 ]"

    - Classe: NBR.E.Avac.Água.Gelada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Avac.Água.Gelada"
        es: "Elementos del Vacío de Agua Fría"
        en: "Elements of Cold-Water-Vac"
      Códigos:
        código.abnt: "[ 3E.50.20 ]"

    - Classe: NBR.E.Avac.Aquecimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Avac.Aquecimento"
        es: "Elementos HVAC. Calefacción"
        en: "HVAC Elements.Heating"
      Códigos:
        código.abnt: "[ 3E.52 ]"

    - Classe: NBR.E.Gases
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Gases"
        es: "Elementos gaseosos"
        en: "Gas Elements"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: NBR.E.Gás.Medicinal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Gás.Medicinal"
        es: "Elementos de gas. Medicinal"
        en: "Elements of Gas.Medicinal"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: NBR.E.Gás.Industrial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Gás.Industrial"
        es: "Elementos Gaseosos. Industriales"
        en: "Gas Elements.Industrial"
      Códigos:
        código.abnt: "[ 3E.54.06 ]"

    - Classe: NBR.E.Gás.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Gás.Especial"
        es: "Elementos Gaseosos. Especial"
        en: "Gas Elements.Special"
      Códigos:
        código.abnt: "[ 3E.54.08 ]"

    - Classe: NBR.E.Equipamento.Mobiliário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Equipamento.Mobiliário"
        es: "Elementos de equipo. Mobiliario"
        en: "Equipment Elements.Furniture"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: NBR.E.Descarga.Atmosférica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Descarga.Atmosférica"
        es: "Elementos de descarga atmosférica"
        en: "Atmospheric Discharge Elements"
      Códigos:
        código.abnt: "[ 3E.60 ]"

    - Classe: NBR.E.Combate.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Combate.Incêndio"
        es: "Elementos de Extinción de Incendios"
        en: "Fire Fighting Elements"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: NBR.E.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Elementos
      Definição:
        pt: "Elementos de Segurança"
        es: "Elementos de seguridad"
        en: "Security Elements"
      Códigos:
        código.abnt: "[ 3E.64 ]"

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
        nome: 3E.Parte5
        classe: NBR.Parte
        Fatos:
          é.pertencente.a: "NBR15965"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Normas"
          subtema: "Parte 5 da NBR 15.965"
          descrição: "Parte 5 - Publicada em 2022"

    - Indivíduo:
        nome: 3E
        classe: NBR.3E
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Normas"
          subtema: "Elementos Construtivos"
          descrição: "Tema 3E - Elementos construtivos - Derivada de Omniclass Tabela 21"

    - Indivíduo:
        nome: 3E.02
        classe: NBR.E.Terrapleno
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Elementos de manejo do terreno"

    - Indivíduo:
        nome: 3E.02.02
        classe: NBR.E.Terrapleno
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Elementos de terrapleno"

    - Indivíduo:
        nome: 3E.02.02.02
        classe: NBR.E.Terrapleno
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Solo"

    - Indivíduo:
        nome: 3E.02.02.04
        classe: NBR.E.Terrapleno
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Camada de solo orgânico"

    - Indivíduo:
        nome: 3E.02.02.06
        classe: NBR.E.Terrapleno
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Platô"

    - Indivíduo:
        nome: 3E.02.02.08
        classe: NBR.E.Terrapleno
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Faixa terraplanada"

    - Indivíduo:
        nome: 3E.02.04
        classe: NBR.E.Muro.Contenção
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Terrapleno"
          descrição: "Elementos de contenção"

    - Indivíduo:
        nome: 3E.02.04.02
        classe: NBR.E.Muro.Contenção
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Muros de contenção"
          descrição: "Muro de arrimo"

    - Indivíduo:
        nome: 3E.02.04.02.02
        classe: NBR.E.Muro.Contenção
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Muros de contenção"
          descrição: "Muro de arrimo por gravidade"

    - Indivíduo:
        nome: 3E.02.04.02.04
        classe: NBR.E.Muro.Contenção
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Muros de contenção"
          descrição: "Muro de arrimo por flexão"

    - Indivíduo:
        nome: 3E.02.04.02.06
        classe: NBR.E.Muro.Contenção
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Muros de contenção"
          descrição: "Muro de gabião"

    - Indivíduo:
        nome: 3E.02.04.02.08
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Muros de contenção"
          descrição: "Muro de flexão"

    - Indivíduo:
        nome: 3E.02.04.04
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Solo grampeado"

    - Indivíduo:
        nome: 3E.02.04.06
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Cortina de contenção"

    - Indivíduo:
        nome: 3E.02.04.06.02
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Contenção escorada"

    - Indivíduo:
        nome: 3E.02.04.06.04
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Contenção não escorada"

    - Indivíduo:
        nome: 3E.02.04.06.06
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Berma"

    - Indivíduo:
        nome: 3E.02.04.06.08
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Cortina de contenção com pranchão"

    - Indivíduo:
        nome: 3E.02.04.06.10
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Cortina de contenção com estacas justapostas"

    - Indivíduo:
        nome: 3E.02.04.06.12
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Cortina de contenção com parede diafragma"

    - Indivíduo:
        nome: 3E.02.06
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Elementos de talude"

    - Indivíduo:
        nome: 3E.02.06.02
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Talude escalonado"

    - Indivíduo:
        nome: 3E.02.06.04
        classe: NBR.E.Contenção.Solo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Coroamento do talude"

    - Indivíduo:
        nome: 3E.02.06.06
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Contenção de solos"
          descrição: "Pé do talude"

    - Indivíduo:
        nome: 3E.02.08
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Elementos de aterro"

    - Indivíduo:
        nome: 3E.02.08.02
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Corte do aterro"

    - Indivíduo:
        nome: 3E.02.08.02.02
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Pé do corte"

    - Indivíduo:
        nome: 3E.02.08.04
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Aterro"

    - Indivíduo:
        nome: 3E.02.08.04.02
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Aterro sobre solo inconsistente"

    - Indivíduo:
        nome: 3E.02.08.04.04
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Berma de equilíbrio do aterro"

    - Indivíduo:
        nome: 3E.02.08.04.06
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Crista do aterro"

    - Indivíduo:
        nome: 3E.02.08.04.08
        classe: NBR.E.Aterro
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Pé do aterro"

    - Indivíduo:
        nome: 3E.02.08.04.10
        classe: NBR.E.Delimitação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aterros"
          descrição: "Corpo do aterro"

    - Indivíduo:
        nome: 3E.02.10
        classe: NBR.E.Delimitação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Delimitação"
          descrição: "Elementos para delimitação de implantação"

    - Indivíduo:
        nome: 3E.02.10.02
        classe: NBR.E.Delimitação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Delimitação"
          descrição: "Cerca para delimitação de implantação"

    - Indivíduo:
        nome: 3E.02.10.04
        classe: NBR.E.Delimitação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Delimitação"
          descrição: "Muro para delimitação de implantação"

    - Indivíduo:
        nome: 3E.02.10.06
        classe: NBR.E.Plantio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Delimitação"
          descrição: "Mureta para delimitação de implantação"

    - Indivíduo:
        nome: 3E.02.12
        classe: NBR.E.Plantio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Plantios"
          descrição: "Elementos de plantio"

    - Indivíduo:
        nome: 3E.02.12.02
        classe: NBR.E.Plantio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Plantios"
          descrição: "Gramas"

    - Indivíduo:
        nome: 3E.02.12.04
        classe: NBR.E.Plantio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Plantios"
          descrição: "Mudas"

    - Indivíduo:
        nome: 3E.02.12.06
        classe: NBR.E.Plantio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Plantios"
          descrição: "Vegetação de pequeno porte"

    - Indivíduo:
        nome: 3E.02.12.08
        classe: NBR.E.Plantio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Plantios"
          descrição: "Vegetação de médio porte"

    - Indivíduo:
        nome: 3E.02.12.10
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Plantios"
          descrição: "Vegetação de grande porte"

    - Indivíduo:
        nome: 3E.04
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de canteiro de obra"

    - Indivíduo:
        nome: 3E.04.02
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de ancoragem temporária"

    - Indivíduo:
        nome: 3E.04.04
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de cimbramento"

    - Indivíduo:
        nome: 3E.04.06
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de escoramento"

    - Indivíduo:
        nome: 3E.04.08
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de marcação"

    - Indivíduo:
        nome: 3E.04.10
        classe: NBR.E.Canteiro.Obra
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de manejo de resíduos"

    - Indivíduo:
        nome: 3E.04.10.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Canteiro de obra"
          descrição: "Elementos de acondicionamento de resíduos"

    - Indivíduo:
        nome: 3E.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos de drenagem"

    - Indivíduo:
        nome: 3E.06.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos de drenagem de transposição de talvegues"

    - Indivíduo:
        nome: 3E.06.02.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Bueiro para transposição de talvegues"

    - Indivíduo:
        nome: 3E.06.02.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Pontilhão para transposição de talvegues"

    - Indivíduo:
        nome: 3E.06.02.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Ponte para transposição de talvegues"

    - Indivíduo:
        nome: 3E.06.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos de drenagem superficial"

    - Indivíduo:
        nome: 3E.06.04.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Valeta de proteção de corte"

    - Indivíduo:
        nome: 3E.06.04.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Valeta de proteção de aterro"

    - Indivíduo:
        nome: 3E.06.04.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Valeta de canteiro central"

    - Indivíduo:
        nome: 3E.06.04.08
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Sarjeta de corte"

    - Indivíduo:
        nome: 3E.06.04.10
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Sarjeta de aterro"

    - Indivíduo:
        nome: 3E.06.04.12
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Descida d'água"

    - Indivíduo:
        nome: 3E.06.04.14
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Saída d'água"

    - Indivíduo:
        nome: 3E.06.04.16
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Caixa coletora de drenagem superficial"

    - Indivíduo:
        nome: 3E.06.04.18
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Bueiro de greide"

    - Indivíduo:
        nome: 3E.06.04.20
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dissipador de energia de drenagem superficial"

    - Indivíduo:
        nome: 3E.06.04.20.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Bacia de amortecimento"

    - Indivíduo:
        nome: 3E.06.04.20.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dissipador continuo"

    - Indivíduo:
        nome: 3E.06.04.22
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Corta-rios"

    - Indivíduo:
        nome: 3E.06.04.24
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno de alívio de muros de arrimo"

    - Indivíduo:
        nome: 3E.06.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos de drenagem do pavimento"

    - Indivíduo:
        nome: 3E.06.06.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Camada drenante"

    - Indivíduo:
        nome: 3E.06.06.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno raso longitudinal"

    - Indivíduo:
        nome: 3E.06.06.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno lateral de base"

    - Indivíduo:
        nome: 3E.06.06.08
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno transversal"

    - Indivíduo:
        nome: 3E.06.08
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos de drenagem subterrânea ou profunda"

    - Indivíduo:
        nome: 3E.06.08.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno profundo"

    - Indivíduo:
        nome: 3E.06.08.02.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno profundo contínuo"

    - Indivíduo:
        nome: 3E.06.08.02.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno profundo descontinuo"

    - Indivíduo:
        nome: 3E.06.08.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno espinha de peixe"

    - Indivíduo:
        nome: 3E.06.08.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Colchão drenante"

    - Indivíduo:
        nome: 3E.06.08.08
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno sub-horizontal"

    - Indivíduo:
        nome: 3E.06.08.10
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Valetão lateral"

    - Indivíduo:
        nome: 3E.06.08.12
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Dreno vertical"

    - Indivíduo:
        nome: 3E.06.10
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos de drenagem de travessia urbana"

    - Indivíduo:
        nome: 3E.06.10.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Sarjeta de drenagem de travessia urbana"

    - Indivíduo:
        nome: 3E.06.10.04
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Boca-de-lobo de drenagem de travessia urbana"

    - Indivíduo:
        nome: 3E.06.10.06
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Poço-de-visita de drenagem de travessia urbana"

    - Indivíduo:
        nome: 3E.06.12
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Elementos geotêxteis"

    - Indivíduo:
        nome: 3E.06.12.02
        classe: NBR.E.Drenagem
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Geotêxtil do tipo tecido"

    - Indivíduo:
        nome: 3E.06.12.04
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Drenagem"
          descrição: "Geotêxtil ido tipo não tecido"

    - Indivíduo:
        nome: 3E.08
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Elementos de tráfego"

    - Indivíduo:
        nome: 3E.08.02
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Elementos de pavimentação"

    - Indivíduo:
        nome: 3E.08.02.02
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Subleito de pavimento"

    - Indivíduo:
        nome: 3E.08.02.04
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Sub-base de pavimento"

    - Indivíduo:
        nome: 3E.08.02.06
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Base de pavimento"

    - Indivíduo:
        nome: 3E.08.02.08
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Rolamento do pavimento"

    - Indivíduo:
        nome: 3E.08.04
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Elementos de balizamento de tráfego"

    - Indivíduo:
        nome: 3E.08.04.02
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Meio-fio"

    - Indivíduo:
        nome: 3E.08.04.04
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Defensa"

    - Indivíduo:
        nome: 3E.08.04.06
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Separador"

    - Indivíduo:
        nome: 3E.08.04.08
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Corrimão"

    - Indivíduo:
        nome: 3E.08.04.10
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Guarda-corpo"

    - Indivíduo:
        nome: 3E.08.04.12
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Guarda-rodas"

    - Indivíduo:
        nome: 3E.08.04.14
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Faixas sonorizadoras"

    - Indivíduo:
        nome: 3E.08.04.16
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Barras de trepidação"

    - Indivíduo:
        nome: 3E.08.04.18
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Quebra-molas"

    - Indivíduo:
        nome: 3E.08.04.20
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Plataforma de tráfego"

    - Indivíduo:
        nome: 3E.08.04.22
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Barreira de tráfego"

    - Indivíduo:
        nome: 3E.08.04.24
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Piso tátil direcional"

    - Indivíduo:
        nome: 3E.08.04.26
        classe: NBR.E.Pavimentação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Piso tátil alerta"

    - Indivíduo:
        nome: 3E.08.06
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pavimentação"
          descrição: "Elementos de conexão de tráfego"

    - Indivíduo:
        nome: 3E.08.06.02
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Rampa"

    - Indivíduo:
        nome: 3E.08.06.02.02
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Lance de rampa"

    - Indivíduo:
        nome: 3E.08.06.02.04
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Patamar de rampa"

    - Indivíduo:
        nome: 3E.08.06.04
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Escada"

    - Indivíduo:
        nome: 3E.08.06.04.02
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Pisada de escada"

    - Indivíduo:
        nome: 3E.08.06.04.04
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Espelho de escada"

    - Indivíduo:
        nome: 3E.08.06.04.06
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Patamar de escada"

    - Indivíduo:
        nome: 3E.08.06.06
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Elevador"

    - Indivíduo:
        nome: 3E.08.06.08
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Monta-carga"

    - Indivíduo:
        nome: 3E.08.06.10
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Plataforma"

    - Indivíduo:
        nome: 3E.08.06.10.02
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Plataforma elevatória"

    - Indivíduo:
        nome: 3E.08.06.10.04
        classe: NBR.E.Circulação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circulações"
          descrição: "Plataforma giratória"

    - Indivíduo:
        nome: 3E.08.08
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Elementos de sinalização"

    - Indivíduo:
        nome: 3E.08.08.02
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização em letra dimensional"

    - Indivíduo:
        nome: 3E.08.08.04
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização em painel"

    - Indivíduo:
        nome: 3E.08.08.06
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização em poste e painel/coluna"

    - Indivíduo:
        nome: 3E.08.08.08
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização com painel iluminado"

    - Indivíduo:
        nome: 3E.08.08.10
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização com painel não iluminado"

    - Indivíduo:
        nome: 3E.08.08.12
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização fotoluminescente"

    - Indivíduo:
        nome: 3E.08.08.14
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização de mensagem eletrônica"

    - Indivíduo:
        nome: 3E.08.08.16
        classe: NBR.E.Sinalização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Sinalização"
          descrição: "Sinalização flutuante"

    - Indivíduo:
        nome: 3E.10
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Elementos de fundações"

    - Indivíduo:
        nome: 3E.10.02
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Elementos de fundações diretas"

    - Indivíduo:
        nome: 3E.10.02.02
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Bloco de fundação"

    - Indivíduo:
        nome: 3E.10.02.04
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Sapata"

    - Indivíduo:
        nome: 3E.10.02.06
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Fundação em grelha"

    - Indivíduo:
        nome: 3E.10.02.08
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Radiar"

    - Indivíduo:
        nome: 3E.10.04
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Elementos de fundações profundas"

    - Indivíduo:
        nome: 3E.10.04.02
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca"

    - Indivíduo:
        nome: 3E.10.04.02.02
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca cravada a percussão"

    - Indivíduo:
        nome: 3E.10.04.02.04
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca cravada por prensagem"

    - Indivíduo:
        nome: 3E.10.04.02.06
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca franki"

    - Indivíduo:
        nome: 3E.10.04.02.08
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca de tubo de ponta fechada"

    - Indivíduo:
        nome: 3E.10.04.02.10
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca escavada rotativa"

    - Indivíduo:
        nome: 3E.10.04.02.12
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca escavada diafragma"

    - Indivíduo:
        nome: 3E.10.04.02.14
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca moldada strauss"

    - Indivíduo:
        nome: 3E.10.04.02.16
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca moldada raiz"

    - Indivíduo:
        nome: 3E.10.04.02.18
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Estaca pré-moldada"

    - Indivíduo:
        nome: 3E.10.04.04
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Tubulão"

    - Indivíduo:
        nome: 3E.10.04.06
        classe: NBR.E.Fundação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Fundações"
          descrição: "Caixão de fundação"

    - Indivíduo:
        nome: 3E.12
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Elementos de estruturas"

    - Indivíduo:
        nome: 3E.12.02
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Elementos estruturais de forma ativa"

    - Indivíduo:
        nome: 3E.12.02.02
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Estrutura de cabo"

    - Indivíduo:
        nome: 3E.12.02.04
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Estrutura de tenda"

    - Indivíduo:
        nome: 3E.12.02.06
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Estrutura de pneumático"

    - Indivíduo:
        nome: 3E.12.02.08
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Estrutura de arco"

    - Indivíduo:
        nome: 3E.12.02.08.02
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco funicular"

    - Indivíduo:
        nome: 3E.12.02.08.02.02
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco achete"

    - Indivíduo:
        nome: 3E.12.02.08.02.04
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arcobotante"

    - Indivíduo:
        nome: 3E.12.02.08.02.06
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco cego"

    - Indivíduo:
        nome: 3E.12.02.08.02.08
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco cruzeiro"

    - Indivíduo:
        nome: 3E.12.02.08.02.10
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco de ogiva"

    - Indivíduo:
        nome: 3E.12.02.08.02.12
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco toral"

    - Indivíduo:
        nome: 3E.12.02.08.02.14
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Formalete"

    - Indivíduo:
        nome: 3E.12.02.08.02.16
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco abatido"

    - Indivíduo:
        nome: 3E.12.02.08.02.18
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco ferradura"

    - Indivíduo:
        nome: 3E.12.02.08.02.20
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco geminado"

    - Indivíduo:
        nome: 3E.12.02.08.02.22
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco gótico"

    - Indivíduo:
        nome: 3E.12.02.08.02.24
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco mourisco"

    - Indivíduo:
        nome: 3E.12.02.08.02.26
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco pleno"

    - Indivíduo:
        nome: 3E.12.02.08.02.28
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco tribolado"

    - Indivíduo:
        nome: 3E.12.02.08.02.30
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura forma ativa"
          descrição: "Arco Tudor"

    - Indivíduo:
        nome: 3E.12.02.08.04
        classe: NBR.E.Estrutura.Forma.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura reticulada"
          descrição: "Estrutura de retículas abobadadas"

    - Indivíduo:
        nome: 3E.12.04
        classe: NBR.E.Estrutura.Vetor.Ativo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura reticulada"
          descrição: "Elementos estruturais de vetor ativo"

    - Indivíduo:
        nome: 3E.12.04.02
        classe: NBR.E.Estrutura.Vetor.Ativo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura reticulada"
          descrição: "Treliça plana"

    - Indivíduo:
        nome: 3E.12.04.04
        classe: NBR.E.Estrutura.Vetor.Ativo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura reticulada"
          descrição: "Treliça combinada"

    - Indivíduo:
        nome: 3E.12.04.06
        classe: NBR.E.Estrutura.Vetor.Ativo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura reticulada"
          descrição: "Treliça curva"

    - Indivíduo:
        nome: 3E.12.04.08
        classe: NBR.E.Estrutura.Vetor.Ativo
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura reticulada"
          descrição: "Treliça espacial"

    - Indivíduo:
        nome: 3E.12.06
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Elementos estruturais de seção ativa"

    - Indivíduo:
        nome: 3E.12.06.02
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Viga"

    - Indivíduo:
        nome: 3E.12.06.02.02
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Verga"

    - Indivíduo:
        nome: 3E.12.06.02.04
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Contraverga"

    - Indivíduo:
        nome: 3E.12.06.04
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Pórtico"

    - Indivíduo:
        nome: 3E.12.06.06
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Malha de viga"

    - Indivíduo:
        nome: 3E.12.06.08
        classe: NBR.E.Estrutura.Seção.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura seção ativa"
          descrição: "Laje"

    - Indivíduo:
        nome: 3E.12.08
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Elementos estruturais de superfície-ativa"

    - Indivíduo:
        nome: 3E.12.08.02
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Estrutura de placas"

    - Indivíduo:
        nome: 3E.12.08.04
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Estrutura de placas dobradas"

    - Indivíduo:
        nome: 3E.12.08.06
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Estrutura de casca"

    - Indivíduo:
        nome: 3E.12.08.06.02
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Casca de curvas simples"

    - Indivíduo:
        nome: 3E.12.08.06.04
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Casca em cúpula"

    - Indivíduo:
        nome: 3E.12.08.06.06
        classe: NBR.E.Estrutura.Superfície.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura superfície ativa"
          descrição: "Casca em sela"

    - Indivíduo:
        nome: 3E.12.10
        classe: NBR.E.Estrutura.Altura.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura altura ativa"
          descrição: "Elementos estruturais de altura-ativa"

    - Indivíduo:
        nome: 3E.12.10.02
        classe: NBR.E.Estrutura.Altura.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura altura ativa"
          descrição: "Estrutura de transmissão vertical de cargas"

    - Indivíduo:
        nome: 3E.12.10.02.02
        classe: NBR.E.Estrutura.Altura.Ativa
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Estrutura altura ativa"
          descrição: "Pilar"

    - Indivíduo:
        nome: 3E.12.12
        classe: NBR.E.Acoplamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acoplamentos"
          descrição: "Elementos de acoplamento estrutural"

    - Indivíduo:
        nome: 3E.12.12.02
        classe: NBR.E.Acoplamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acoplamentos"
          descrição: "Acoplamento elástico"

    - Indivíduo:
        nome: 3E.12.12.04
        classe: NBR.E.Acoplamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acoplamentos"
          descrição: "Acoplamento flexível"

    - Indivíduo:
        nome: 3E.12.12.06
        classe: NBR.E.Acoplamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acoplamentos"
          descrição: "Acoplamento seco"

    - Indivíduo:
        nome: 3E.12.12.08
        classe: NBR.E.Acoplamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acoplamentos"
          descrição: "Acoplamento úmido"

    - Indivíduo:
        nome: 3E.12.12.10
        classe: NBR.E.Acoplamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acoplamentos"
          descrição: "Ancoragem"

    - Indivíduo:
        nome: 3E.14
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Elementos de vedações"

    - Indivíduo:
        nome: 3E.14.02
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Parede"

    - Indivíduo:
        nome: 3E.14.02.02
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Núcleo de parede"

    - Indivíduo:
        nome: 3E.14.02.04
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Acabamento de parede"

    - Indivíduo:
        nome: 3E.14.04
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Cobertura"

    - Indivíduo:
        nome: 3E.14.04.02
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Telhado"

    - Indivíduo:
        nome: 3E.14.04.02.02
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Cumeeira"

    - Indivíduo:
        nome: 3E.14.04.02.04
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Espigão"

    - Indivíduo:
        nome: 3E.14.04.02.06
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Rincão"

    - Indivíduo:
        nome: 3E.14.04.02.08
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Beiral"

    - Indivíduo:
        nome: 3E.14.04.02.10
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Telhamento"

    - Indivíduo:
        nome: 3E.14.04.02.12
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Tesoura"

    - Indivíduo:
        nome: 3E.14.04.02.14
        classe: NBR.E.Vedação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Vedações"
          descrição: "Pontalete"

    - Indivíduo:
        nome: 3E.16
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Elementos de acabamentos"

    - Indivíduo:
        nome: 3E.16.02
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Pisos"

    - Indivíduo:
        nome: 3E.16.02.02
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Contrapiso"

    - Indivíduo:
        nome: 3E.16.02.04
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Revestimento de piso"

    - Indivíduo:
        nome: 3E.16.02.06
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Soleira"

    - Indivíduo:
        nome: 3E.16.02.08
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Pingadeira"

    - Indivíduo:
        nome: 3E.16.02.10
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Tropicão"

    - Indivíduo:
        nome: 3E.16.04
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Forros"

    - Indivíduo:
        nome: 3E.16.04.02
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Painel de forro"

    - Indivíduo:
        nome: 3E.16.04.04
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Pendural"

    - Indivíduo:
        nome: 3E.16.04.06
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Junta de dilatação de forro"

    - Indivíduo:
        nome: 3E.16.04.08
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Tabica"

    - Indivíduo:
        nome: 3E.16.06
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Acabamentos de paredes"

    - Indivíduo:
        nome: 3E.16.06.02
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Cantoneira para paredes"

    - Indivíduo:
        nome: 3E.16.06.04
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Rodapé"

    - Indivíduo:
        nome: 3E.16.06.06
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Rodameio"

    - Indivíduo:
        nome: 3E.16.06.08
        classe: NBR.E.Acabamento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acabamentos"
          descrição: "Sanca"

    - Indivíduo:
        nome: 3E.18
        classe: NBR.E.Impermeabilização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Impermeabilização"
          descrição: "Elementos de impermeabilização"

    - Indivíduo:
        nome: 3E.18.02
        classe: NBR.E.Impermeabilização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Impermeabilização"
          descrição: "Elementos de regularização da impermeabilização"

    - Indivíduo:
        nome: 3E.18.04
        classe: NBR.E.Impermeabilização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Impermeabilização"
          descrição: "Elementos impermeabilizante"

    - Indivíduo:
        nome: 3E.18.06
        classe: NBR.E.Impermeabilização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Impermeabilização"
          descrição: "Elementos de isolamento térmico da impermeabilização"

    - Indivíduo:
        nome: 3E.18.08
        classe: NBR.E.Impermeabilização
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Impermeabilização"
          descrição: "Elementos de proteção mecânica da impermeabilização"

    - Indivíduo:
        nome: 3E.20
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Elementos de aberturas"

    - Indivíduo:
        nome: 3E.20.02
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Elementos de aberturas para circulação"

    - Indivíduo:
        nome: 3E.20.02.02
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Portas"

    - Indivíduo:
        nome: 3E.20.02.02.02
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Porta de correr"

    - Indivíduo:
        nome: 3E.20.02.02.04
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Porta de girar"

    - Indivíduo:
        nome: 3E.20.02.02.06
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Porta camarão"

    - Indivíduo:
        nome: 3E.20.02.02.08
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Porta de enrolar"

    - Indivíduo:
        nome: 3E.20.02.02.10
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Porta pivotante"

    - Indivíduo:
        nome: 3E.20.02.02.12
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Porta giratória"

    - Indivíduo:
        nome: 3E.20.02.04
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Alçapões"

    - Indivíduo:
        nome: 3E.20.04
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Elementos de aberturas para ventilação e iluminação natural"

    - Indivíduo:
        nome: 3E.20.04.02
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Janelas"

    - Indivíduo:
        nome: 3E.20.04.02.02
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Janela de correr"

    - Indivíduo:
        nome: 3E.20.04.02.04
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Janela pivotante"

    - Indivíduo:
        nome: 3E.20.04.02.06
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Janela basculante"

    - Indivíduo:
        nome: 3E.20.04.02.08
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Janela projetante"

    - Indivíduo:
        nome: 3E.20.04.02.10
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Janela guilhotina"

    - Indivíduo:
        nome: 3E.20.04.04
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Domus"

    - Indivíduo:
        nome: 3E.20.04.06
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Cúpula"

    - Indivíduo:
        nome: 3E.20.04.08
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Clarabola"

    - Indivíduo:
        nome: 3E.20.04.10
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Átrio para iluminação e ventilação"

    - Indivíduo:
        nome: 3E.20.04.12
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Lanternim"

    - Indivíduo:
        nome: 3E.20.04.14
        classe: NBR.E.Abertura
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Aberturas"
          descrição: "Shed"

    - Indivíduo:
        nome: 3E.22
        classe: NBR.E.Acústico
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acústica"
          descrição: "Elementos acústicos"

    - Indivíduo:
        nome: 3E.22.02
        classe: NBR.E.Acústico
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acústica"
          descrição: "Elementos absorvedores"

    - Indivíduo:
        nome: 3E.22.04
        classe: NBR.E.Acústico
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acústica"
          descrição: "Elementos de barreira"

    - Indivíduo:
        nome: 3E.22.06
        classe: NBR.E.Acústico
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acústica"
          descrição: "Elementos atenuadores"

    - Indivíduo:
        nome: 3E.22.08
        classe: NBR.E.Acústico
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Acústica"
          descrição: "Elementos de enclausuramento"

    - Indivíduo:
        nome: 3E.24
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos de redes de transmissão de eletricidade"

    - Indivíduo:
        nome: 3E.24.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Linhas de transmissão"

    - Indivíduo:
        nome: 3E.24.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Rede de distribuição"

    - Indivíduo:
        nome: 3E.24.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Subestação de distribuição"

    - Indivíduo:
        nome: 3E.24.08
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Transformador de distribuição"

    - Indivíduo:
        nome: 3E.26
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos de instalações prediais de eletricidade"

    - Indivíduo:
        nome: 3E.26.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Ramais de fornecimento de corrente"

    - Indivíduo:
        nome: 3E.26.02.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Ramal de ligação"

    - Indivíduo:
        nome: 3E.26.02.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Ramal de entrada"

    - Indivíduo:
        nome: 3E.26.02.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Ramal alimentador"

    - Indivíduo:
        nome: 3E.26.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos para a interrupção de corrente"

    - Indivíduo:
        nome: 3E.26.04.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Fusíveis"

    - Indivíduo:
        nome: 3E.26.04.02.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Fusível para proteção de uso geral"

    - Indivíduo:
        nome: 3E.26.04.02.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Fusível de circuitos motores"

    - Indivíduo:
        nome: 3E.26.04.02.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Fusível para proteção de semicondutores"

    - Indivíduo:
        nome: 3E.26.04.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Disjuntores"

    - Indivíduo:
        nome: 3E.26.04.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Dispositivo diferencial-residual (DR)"

    - Indivíduo:
        nome: 3E.26.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos para o isolamento de corrente"

    - Indivíduo:
        nome: 3E.26.06.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Seccionador"

    - Indivíduo:
        nome: 3E.26.06.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Isolador"

    - Indivíduo:
        nome: 3E.26.06.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Resistor de aterramento"

    - Indivíduo:
        nome: 3E.26.06.08
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Disparador diferencial"

    - Indivíduo:
        nome: 3E.26.06.10
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Limitador de sobretensões"

    - Indivíduo:
        nome: 3E.26.08
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos para a estabilização de corrente"

    - Indivíduo:
        nome: 3E.26.08.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Dispositivo de proteção contra sobretensões elétricas (DPS-e)"

    - Indivíduo:
        nome: 3E.26.08.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Dispositivo de proteção contra surtos"

    - Indivíduo:
        nome: 3E.26.08.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Barramento de equipotencialização principal (BEP)"

    - Indivíduo:
        nome: 3E.26.10
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos para dispersão de descargas elétricas"

    - Indivíduo:
        nome: 3E.26.10.02
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Aterramento funcional"

    - Indivíduo:
        nome: 3E.26.10.04
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Aterramento de proteção"

    - Indivíduo:
        nome: 3E.26.10.06
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Aterramento de trabalho"

    - Indivíduo:
        nome: 3E.26.10.08
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Aterramento para entrada de energiaientrada de serviço"

    - Indivíduo:
        nome: 3E.26.10.10
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Rede captora de descargas"

    - Indivíduo:
        nome: 3E.26.10.12
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Eletrodo para a dispersão de descargas elétricas"

    - Indivíduo:
        nome: 3E.26.10.14
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Descida de descarga"

    - Indivíduo:
        nome: 3E.26.10.16
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Condutor de descida"

    - Indivíduo:
        nome: 3E.26.10.18
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Condutor de equipotencialização"

    - Indivíduo:
        nome: 3E.26.10.20
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Barramento de equipotencialização funcional"

    - Indivíduo:
        nome: 3E.26.10.22
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Conector de medição"

    - Indivíduo:
        nome: 3E.26.10.24
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Anel de cintamento"

    - Indivíduo:
        nome: 3E.26.10.26
        classe: NBR.E.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Caixa de equalização"

    - Indivíduo:
        nome: 3E.26.12
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Elétrica"
          descrição: "Elementos para a distribuição de corrente"

    - Indivíduo:
        nome: 3E.26.12.02
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuitos"

    - Indivíduo:
        nome: 3E.26.12.02.02
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito de alta-tensão"

    - Indivíduo:
        nome: 3E.26.12.02.04
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito de baixa tensão"

    - Indivíduo:
        nome: 3E.26.12.02.06
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito de corrente alternada"

    - Indivíduo:
        nome: 3E.26.12.02.08
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito de corrente contínua"

    - Indivíduo:
        nome: 3E.26.12.02.10
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito monofásico"

    - Indivíduo:
        nome: 3E.26.12.02.12
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito bifásico"

    - Indivíduo:
        nome: 3E.26.12.02.14
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Circuito trifásico"

    - Indivíduo:
        nome: 3E.26.12.04
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Quadro de distribuição residencial"

    - Indivíduo:
        nome: 3E.26.12.06
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Painel geral de baixa tensão"

    - Indivíduo:
        nome: 3E.26.14
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Elementos para a transformação de corrente"

    - Indivíduo:
        nome: 3E.26.14.02
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Transformador diferencial"

    - Indivíduo:
        nome: 3E.26.14.04
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Transformador de corrente"

    - Indivíduo:
        nome: 3E.26.14.06
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Transformador de potência"

    - Indivíduo:
        nome: 3E.26.16
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Elementos para o acionamento de corrente"

    - Indivíduo:
        nome: 3E.26.16.02
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Interruptores"

    - Indivíduo:
        nome: 3E.26.16.04
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Controladores de intensidade - dimmer"

    - Indivíduo:
        nome: 3E.26.18
        classe: NBR.E.Circuito.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Circuitos de elétrica"
          descrição: "Elementos para o fornecimento de corrente"

    - Indivíduo:
        nome: 3E.26.20
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Elementos condutores de corrente"

    - Indivíduo:
        nome: 3E.26.20.02
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor para baixa tensão"

    - Indivíduo:
        nome: 3E.26.20.04
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor para uso geral"

    - Indivíduo:
        nome: 3E.26.20.06
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor para uso específico"

    - Indivíduo:
        nome: 3E.26.20.08
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor de fase"

    - Indivíduo:
        nome: 3E.26.20.10
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor neutro"

    - Indivíduo:
        nome: 3E.26.20.12
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor-terra"

    - Indivíduo:
        nome: 3E.26.20.14
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor de retorno"

    - Indivíduo:
        nome: 3E.26.20.16
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutor pen"

    - Indivíduo:
        nome: 3E.26.22
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Elementos para a proteção de condutores"

    - Indivíduo:
        nome: 3E.26.22.02
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Condutos"

    - Indivíduo:
        nome: 3E.26.22.04
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Fixadores"

    - Indivíduo:
        nome: 3E.26.22.06
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Grampos"

    - Indivíduo:
        nome: 3E.26.22.08
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Suportes"

    - Indivíduo:
        nome: 3E.26.22.10
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Conectores"

    - Indivíduo:
        nome: 3E.26.22.10.02
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Derivadores"

    - Indivíduo:
        nome: 3E.26.22.10.04
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Emendas"

    - Indivíduo:
        nome: 3E.26.22.10.06
        classe: NBR.E.Condutor.Elétrica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Condutores de elétrica"
          descrição: "Terminais"

    - Indivíduo:
        nome: 3E.28
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Elementos de iluminação"

    - Indivíduo:
        nome: 3E.28.02
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Elementos de iluminação de uso geral"

    - Indivíduo:
        nome: 3E.28.02.02
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Fluxo luminoso direto"

    - Indivíduo:
        nome: 3E.28.02.04
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Fluxo luminoso indireto"

    - Indivíduo:
        nome: 3E.28.02.06
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Fluxo luminoso semidireto"

    - Indivíduo:
        nome: 3E.28.02.08
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Fluxo luminoso semi-indireto"

    - Indivíduo:
        nome: 3E.28.02.10
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Fluxo luminoso geral-difuso"

    - Indivíduo:
        nome: 3E.28.04
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Elementos para modificar fluxos luminosos"

    - Indivíduo:
        nome: 3E.28.04.02
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Superfície de absorção"

    - Indivíduo:
        nome: 3E.28.04.04
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Superfície de refração"

    - Indivíduo:
        nome: 3E.28.04.06
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Superfície de reflexão"

    - Indivíduo:
        nome: 3E.28.04.08
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Superfície de difusão"

    - Indivíduo:
        nome: 3E.28.04.10
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Superfície louver"

    - Indivíduo:
        nome: 3E.28.06
        classe: NBR.E.Iluminação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Elementos de iluminação de emergência"

    - Indivíduo:
        nome: 3E.30
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Iluminação"
          descrição: "Elementos de ventilação e exaustão"

    - Indivíduo:
        nome: 3E.30.02
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Elementos de ventilação"

    - Indivíduo:
        nome: 3E.30.02.02
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Ventilador centrífugo"

    - Indivíduo:
        nome: 3E.30.02.04
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Ventilador axial ou tipo hélice"

    - Indivíduo:
        nome: 3E.30.04
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Elementos de exaustão"

    - Indivíduo:
        nome: 3E.30.04.02
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Captor de exaustão"

    - Indivíduo:
        nome: 3E.30.04.04
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Duto de ar de exaustão"

    - Indivíduo:
        nome: 3E.30.04.06
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Ventilador de exaustão"

    - Indivíduo:
        nome: 3E.30.04.08
        classe: NBR.E.Ventilação
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Ventilação"
          descrição: "Chaminé de exaustão"

    - Indivíduo:
        nome: 3E.32
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos de rede de distribuição de telecomunicações"

    - Indivíduo:
        nome: 3E.32.02
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos de rede de distribuição de telefonia"

    - Indivíduo:
        nome: 3E.32.02.02
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos da rede primária de distribuição de telefonia"

    - Indivíduo:
        nome: 3E.32.02.04
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos da rede secundária de distribuição de telefonia"

    - Indivíduo:
        nome: 3E.32.04
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para redes de rádio"

    - Indivíduo:
        nome: 3E.32.06
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para redes de tv"

    - Indivíduo:
        nome: 3E.32.08
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para distribuição de internet"

    - Indivíduo:
        nome: 3E.34
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos de instalações prediais de telecomunicações"

    - Indivíduo:
        nome: 3E.34.02
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos de instalações de telefonia"

    - Indivíduo:
        nome: 3E.34.02.02
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos de entrada telefônica"

    - Indivíduo:
        nome: 3E.34.02.04
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos de ramais de entrada telefônica"

    - Indivíduo:
        nome: 3E.34.02.06
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para distribuição interna de telefonia"

    - Indivíduo:
        nome: 3E.34.04
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para instalações de internet"

    - Indivíduo:
        nome: 3E.34.06
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para instalações de recepção de sinal de rádio"

    - Indivíduo:
        nome: 3E.34.08
        classe: NBR.E.Telecom
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Telecomunicação"
          descrição: "Elementos para instalações de recepção de sinal de tv"

    - Indivíduo:
        nome: 3E.36
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para sistemas de abastecimento de água"

    - Indivíduo:
        nome: 3E.36.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para captação de água bruta"

    - Indivíduo:
        nome: 3E.36.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para adução de água bruta"

    - Indivíduo:
        nome: 3E.36.06
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para reservação de ágquabruta"

    - Indivíduo:
        nome: 3E.36.08
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para tratamento de água bruta"

    - Indivíduo:
        nome: 3E.36.10
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para adução de água potável"

    - Indivíduo:
        nome: 3E.36.12
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para reservação de água potável"

    - Indivíduo:
        nome: 3E.36.14
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição de água potável"

    - Indivíduo:
        nome: 3E.36.14.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição direta de água potável"

    - Indivíduo:
        nome: 3E.36.14.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição indireta de água potável"

    - Indivíduo:
        nome: 3E.36.14.04.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição indireta de água potável sem bombeamento"

    - Indivíduo:
        nome: 3E.36.14.04.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição indireta de água potável com bombeamento"

    - Indivíduo:
        nome: 3E.36.14.06
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição mista de água potável"

    - Indivíduo:
        nome: 3E.36.14.08
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos para distribuição hidropneumática de água potável"

    - Indivíduo:
        nome: 3E.38
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos de instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos alimentadores em instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.02.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Ramal de alimentação de água"

    - Indivíduo:
        nome: 3E.38.02.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Alimentador de água"

    - Indivíduo:
        nome: 3E.38.02.06
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Cavalete de água"

    - Indivíduo:
        nome: 3E.38.02.08
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Reservatório de água"

    - Indivíduo:
        nome: 3E.38.02.10
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Condutor de recalque de água"

    - Indivíduo:
        nome: 3E.38.02.12
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Dispositivo para sucção de água"

    - Indivíduo:
        nome: 3E.38.02.14
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Dispositivo para ventilação de água"

    - Indivíduo:
        nome: 3E.38.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos extravasores em instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.04.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Tubulação para extravasão de água"

    - Indivíduo:
        nome: 3E.38.04.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Tubulação para limpeza de água"

    - Indivíduo:
        nome: 3E.38.06
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos distribuidores em instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.06.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Barrilete de água"

    - Indivíduo:
        nome: 3E.38.06.02.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Barrilete de água unificado"

    - Indivíduo:
        nome: 3E.38.06.02.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Barrilete de água ramificado"

    - Indivíduo:
        nome: 3E.38.06.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Prumada de água"

    - Indivíduo:
        nome: 3E.38.06.06
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Coluna de água"

    - Indivíduo:
        nome: 3E.38.06.08
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Ramal de distribuição de água"

    - Indivíduo:
        nome: 3E.38.06.10
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Sub-ramal de distribuição de água"

    - Indivíduo:
        nome: 3E.38.08
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos conectores em instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos aquecedores para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Aquecedor elétrico para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10.02.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Aquecedor elétrico de passagem para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10.02.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Aquecedor elétrico por acumulação para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Aquecedor a gás para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10.04.02
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Aquecedor a gás de passagem para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.10.04.04
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Aquecedor a gás por acumulação para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.12
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos de isolamento térmico para instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.14
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos controladores de fluxo em instalações hidráulicas"

    - Indivíduo:
        nome: 3E.38.16
        classe: NBR.E.Abastecimento.Água
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Abastecimento de água"
          descrição: "Elementos terminais em instalações hidráulicas"

    - Indivíduo:
        nome: 3E.40
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Elementos de instalações de água pluvial"

    - Indivíduo:
        nome: 3E.40.02
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Elementos para captação de águas pluviais"

    - Indivíduo:
        nome: 3E.40.04
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Elementos para inspeção de instalações de água pluvial"

    - Indivíduo:
        nome: 3E.40.06
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Elementos para tratamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.06.02
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Dispositivo de descarte das primeiras águas"

    - Indivíduo:
        nome: 3E.40.06.04
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Separador de materiais grosseiros para aproveitamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.06.06
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Sistema de tratamento e desinfecção para aproveitamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.06.08
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Reservatório para aproveitamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.06.10
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Bomba de recalque para aproveitamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.06.12
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Poço de infiltração para aproveitamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.06.14
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Extravasor para aproveitamento de águas pluviais"

    - Indivíduo:
        nome: 3E.40.08
        classe: NBR.E.Pluvial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Pluvial"
          descrição: "Elementos para esgotamento de águas pluviais"

    - Indivíduo:
        nome: 3E.42
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos de instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos controladores de fluxo em instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.02.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Válvula de retenção de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.02.02.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Tipo leve"

    - Indivíduo:
        nome: 3E.42.02.02.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Tipo pesado"

    - Indivíduo:
        nome: 3E.42.02.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Registro de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.02.04.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Registro globo aberto"

    - Indivíduo:
        nome: 3E.42.02.04.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Registro gaveta aberto"

    - Indivíduo:
        nome: 3E.42.02.04.06
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Registro ângulo aberto"

    - Indivíduo:
        nome: 3E.42.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos coletores em instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.04.02.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Coletor de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.04.04.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Sub-coletor de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.06.06
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos distribuidores em instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.06.06.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Distribuição primária de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.06.06.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Distribuição secundária de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.06.06.06
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Ramal de esgoto de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.06.08
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Ramal de descarga de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.06.10
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Prumada de queda de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.06.12
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Coluna de queda de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.08
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos conectores em instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.10
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos para ventilação em instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.10.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Ramal de ventilação de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.10.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Coluna de ventilação de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.10.06
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Ventilador primário de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.10.08
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Ventilador secundário de instalação sanitária"

    - Indivíduo:
        nome: 3E.42.12
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos de inspeção de instalações sanitárias"

    - Indivíduo:
        nome: 3E.42.14
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Elementos de reúso de águas cinzas"

    - Indivíduo:
        nome: 3E.42.14.02
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Coleta de reúso de águas cinzas"

    - Indivíduo:
        nome: 3E.42.14.04
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Estação de tratamento de reúso de águas cinzas"

    - Indivíduo:
        nome: 3E.42.14.06
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Reservatório de reúso de águas cinzas"

    - Indivíduo:
        nome: 3E.42.14.08
        classe: NBR.E.Instalação.Sanitária
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Instalação sanitária"
          descrição: "Terminal de reúso de águas cinzas"

    - Indivíduo:
        nome: 3E.42.16
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para esgotamento sanitário local"

    - Indivíduo:
        nome: 3E.42.16.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Fossa séptica"

    - Indivíduo:
        nome: 3E.42.16.02.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Sumidouro"

    - Indivíduo:
        nome: 3E.42.16.02.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Caixa de distribuição"

    - Indivíduo:
        nome: 3E.42.16.02.06
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Vala de infiltração"

    - Indivíduo:
        nome: 3E.42.16.02.08
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Galeria filtrante"

    - Indivíduo:
        nome: 3E.42.16.02.10
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Fossa seca"

    - Indivíduo:
        nome: 3E.42.16.02.12
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Fossa negra"

    - Indivíduo:
        nome: 3E.42.18
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para esgotamento sanitário via rede coletora"

    - Indivíduo:
        nome: 3E.42.18.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Bacia de drenagem para a rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.42.18.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Caixa de passagem para a rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.42.18.06
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Ligação predial para a rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos da rede de esgotamento sanitário"

    - Indivíduo:
        nome: 3E.44.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos coletores de esgoto"

    - Indivíduo:
        nome: 3E.44.02.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Tubulação da rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.02.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Estação elevatória de rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.02.04.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Bomba de rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.02.04.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Poço de sucção de rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.02.04.06
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Canalização de sucção de rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.02.04.08
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Recalque de rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.02.04.10
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Dispositivo acessório de rede coletora de esgoto"

    - Indivíduo:
        nome: 3E.44.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Grade para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Tanque de areia para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.06
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Decantador primário para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.08
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Câmara de aeração para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.10
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Decantador secundário para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.12
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Digestor anaeróbio de para tratamento de esgoto"

    - Indivíduo:
        nome: 3E.44.04.14
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Emissário de estação de tratamento de esgoto"

    - Indivíduo:
        nome: 3E.48
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos de tratamento de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para sistemas de coleta de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.04
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para tratamento mecânico de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.04.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Compactador de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.06
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para tratamento bioquímico de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.06.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Composteira de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.08
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para tratamento térmico de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.08.02
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Forno de incineração de resíduos sólidos"

    - Indivíduo:
        nome: 3E.48.10
        classe: NBR.E.Esgotamento.Sanitário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Esgotamento sanitário"
          descrição: "Elementos para a destinação de resíduos sólidos"

    - Indivíduo:
        nome: 3E.50
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos de distribuição em sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.02.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Isolamento térmico de rede de dutos"

    - Indivíduo:
        nome: 3E.50.02.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Duto flexível para distribuição de ar refrigerado"

    - Indivíduo:
        nome: 3E.50.02.06
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Duto rígido para distribuição de ar refrigerado"

    - Indivíduo:
        nome: 3E.50.02.08
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Duto convencional retangular aparente"

    - Indivíduo:
        nome: 3E.50.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para difusão de ar"

    - Indivíduo:
        nome: 3E.50.04.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Boca de ar"

    - Indivíduo:
        nome: 3E.50.04.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Difusor de insuflamento"

    - Indivíduo:
        nome: 3E.50.04.06
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Difusor de retorno"

    - Indivíduo:
        nome: 3E.50.04.08
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Grelha de insuflamento"

    - Indivíduo:
        nome: 3E.50.04.10
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Grelha de retorno"

    - Indivíduo:
        nome: 3E.50.04.12
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Tomada de ar externo"

    - Indivíduo:
        nome: 3E.50.04.14
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ventilador para distribuição de ar"

    - Indivíduo:
        nome: 3E.50.06
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para troca de calor de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.06.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Evaporador para troca de calor de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.06.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Condensador para troca de calor de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.08
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos de compressão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.08.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Compressor de êmbolo"

    - Indivíduo:
        nome: 3E.50.08.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Compressor de parafuso"

    - Indivíduo:
        nome: 3E.50.08.06
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Compressor de palheta"

    - Indivíduo:
        nome: 3E.50.08.08
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Compressor centrífugo"

    - Indivíduo:
        nome: 3E.50.08.10
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Compressor scroll"

    - Indivíduo:
        nome: 3E.50.10
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ramal de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Válvula de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.06
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Depósito de água de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.08
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Secador de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.10
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Filtro de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.12
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Termostato de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.14
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Fréon de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.10.14.02
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Fréon gasoso"

    - Indivíduo:
        nome: 3E.50.10.14.04
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Fréon líquido"

    - Indivíduo:
        nome: 3E.50.10.16
        classe: NBR.E.Avac
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Dreno de expansão de sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.12
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos de sistemas de água gelada em sistemas de refrigeração"

    - Indivíduo:
        nome: 3E.50.12.02
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Resfriador a água"

    - Indivíduo:
        nome: 3E.50.12.04
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Resfriador a ar"

    - Indivíduo:
        nome: 3E.50.12.06
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Fan coil"

    - Indivíduo:
        nome: 3E.50.12.08
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Torre de resfriamento"

    - Indivíduo:
        nome: 3E.50.12.10.02
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Torre atmosférica"

    - Indivíduo:
        nome: 3E.50.12.10.04
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Torre de corrente de ar forçado"

    - Indivíduo:
        nome: 3E.50.12.10.06
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Torre de corrente de ar induzido"

    - Indivíduo:
        nome: 3E.50.12.12
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Bomba de água gelada"

    - Indivíduo:
        nome: 3E.50.12.14
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Tanque de expansão"

    - Indivíduo:
        nome: 3E.50.12.16
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Termoacumulação de gelo"

    - Indivíduo:
        nome: 3E.50.14
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Elementos de expansão direta - condensação a água"

    - Indivíduo:
        nome: 3E.50.14.02
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Bomba de água de condensação"

    - Indivíduo:
        nome: 3E.50.14.04
        classe: NBR.E.Avac.Torres
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Caixa d'água de condensação a água"

    - Indivíduo:
        nome: 3E.50.16
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Elementos de expansão direta - unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.02
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Unidade compacta de condensação a água"

    - Indivíduo:
        nome: 3E.50.16.04
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Torre de resfriamento para unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.06
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Bomba para unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.08
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Ramal de recalque para unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.10
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Ramal de retorno para unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.12
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Registro de gaveta para unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.14
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Registro de globo para unidades compactas"

    - Indivíduo:
        nome: 3E.50.16.16
        classe: NBR.E.Avac.Compacta
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Válvula de retenção para unidades compactas"

    - Indivíduo:
        nome: 3E.50.18
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Elementos para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.02
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Entrada de água para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.04
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Ladrão para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.06
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Registros e válvulas"
          descrição: "Caixa de expansão para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.08
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Bomba para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.10
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Bomba de circulação para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.12
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Torres e bombas"
          descrição: "Bomba de condensação para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.14
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Resfriador para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.16
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Depósito para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.18
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Alimentador principal para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.18.20
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Válvula de alívio de pressão para sistemas de expansão indireta de  água gelada"

    - Indivíduo:
        nome: 3E.50.18.22
        classe: NBR.E.Avac.Expansão
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Válvula de três vias para sistemas de expansão indireta de água gelada"

    - Indivíduo:
        nome: 3E.50.20
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.02
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Alimentação de água gelada"

    - Indivíduo:
        nome: 3E.50.20.04
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Retorno de água gelada"

    - Indivíduo:
        nome: 3E.50.20.06
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Alimentação de água de condensação"

    - Indivíduo:
        nome: 3E.50.20.08
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Retorno de água de condensação"

    - Indivíduo:
        nome: 3E.50.20.10
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Bomba para o sistema de condensação"

    - Indivíduo:
        nome: 3E.50.20.12
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Bomba para o sistema de água gelada"

    - Indivíduo:
        nome: 3E.50.20.14
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Resfriador para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.16
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Manômetro para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.18
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Termômetro para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.20
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Flow switch"

    - Indivíduo:
        nome: 3E.50.20.22
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Flow meter"

    - Indivíduo:
        nome: 3E.50.20.24
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Redução concêntrica para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.26
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Redução excêntrica para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.28
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Filtro de linha para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.50.20.30
        classe: NBR.E.Avac.Água.Gelada
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Amortecedor de vibração para instalação central de água gelada"

    - Indivíduo:
        nome: 3E.52
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos de sistemas de aquecimento"

    - Indivíduo:
        nome: 3E.52.02
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para sistemas de aquecimento solar ativo"

    - Indivíduo:
        nome: 3E.52.02.02
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Coletor de placa plana"

    - Indivíduo:
        nome: 3E.52.02.04
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Tanque de armazenamento para líquido quente"

    - Indivíduo:
        nome: 3E.52.02.06
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Bomba para sistemas de aquecimento solar ativo"

    - Indivíduo:
        nome: 3E.52.02.08
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ventilador para sistemas de aquecimento solar ativo"

    - Indivíduo:
        nome: 3E.52.02.10
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Serpentina para sistemas de aquecimento solar ativo"

    - Indivíduo:
        nome: 3E.52.02.12
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Duto para sistemas de aquecimento solar ativo"

    - Indivíduo:
        nome: 3E.52.02.14
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Difusor para sistemas de aquecimento solar ativo"

    - Indivíduo:
        nome: 3E.52.04
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.02
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Caldeira para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.04
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Tanque de compressão para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.06
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Bomba para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.08
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ramal de distribuição para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.10
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Válvula de pressão para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.12
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Válvula de controle para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.04.14
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Radiador de calor para sistemas de aquecimento hidrônico por água quente"

    - Indivíduo:
        nome: 3E.52.06
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.06.02
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Caldeira para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.06.04
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Bomba de vácuo para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.06.06
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ramal de alimentação para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.06.08
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ramal de retorno da água para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.06.10
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Válvula de controle para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.06.12
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Radiador para sistemas de aquecimento a vapor"

    - Indivíduo:
        nome: 3E.52.08
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Elementos para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.52.08.02
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Combustor para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.52.08.04
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Ventilador para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.52.08.06
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Filtro de poeira para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.52.08.08
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Tanque de óleo para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.52.08.10
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Duto de insuflamento para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.52.08.12
        classe: NBR.E.Avac.Aquecimento
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Avac"
          descrição: "Duto de retorno para sistemas de aquecimento por ar quente"

    - Indivíduo:
        nome: 3E.54
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos de instalações de gases"

    - Indivíduo:
        nome: 3E.54.02
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos para instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.02
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos alimentadores em instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.04
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos distribuidores em instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.04.02
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Prumada de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.04.04
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Ramal de distribuição de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.04.06
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Sub-ramal de distribuição de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.06
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos conectores em instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.08
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos controladores de fluxo em instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.08.02
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Regulador individual para instalação de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.08.04
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Regulador coletivo para instalação de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.10
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos medidores de consumo em instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.10.02
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Medidor individual para instalação de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.10.04
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Medidor coletivo para instalação de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.02.12
        classe: NBR.E.Gases
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases"
          descrição: "Elementos terminais em instalações de gases combustíveis"

    - Indivíduo:
        nome: 3E.54.04
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos para instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.02
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos alimentadores em instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.04
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos para tratamento em instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.06
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos distribuidores em instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.08
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos conectores em instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.10
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos controladores de fluxo em instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.12
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos para monitoramento de instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.12.02
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Painel de alarme de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.12.04
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Painel repetidor de alarme para instalações prediais de gases medicinais"

    - Indivíduo:
        nome: 3E.54.04.14
        classe: NBR.E.Gás.Medicinal
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases medicinais"
          descrição: "Elementos terminais em instalações de gases medicinais"

    - Indivíduo:
        nome: 3E.54.06
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos para instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.02
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos alimentadores em instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.04
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos para tratamento em instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.06
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos distribuidores em instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.08
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos conectores em instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.10
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos controladores de fluxo em instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.12
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos para monitoramento de instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.12.02
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Painel de alarme de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.12.04
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Painel repetidor de alarme para instalações prediais de gases industriais"

    - Indivíduo:
        nome: 3E.54.06.14
        classe: NBR.E.Gás.Industrial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases industriais"
          descrição: "Elementos terminais em instalações de gases industriais"

    - Indivíduo:
        nome: 3E.54.08
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos para instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.02
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos alimentadores em instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.04
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos para tratamento em instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.06
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos distribuidores em instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.08
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos conectores em instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.10
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos controladores de fluxo em instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.12
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos para monitoramento de instalações de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.12.02
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Painel de alarme de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.12.04
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Painel repetidor de alarme para instalações prediais de gases especiais"

    - Indivíduo:
        nome: 3E.54.08.14
        classe: NBR.E.Gás.Especial
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Gases especiais"
          descrição: "Elementos terminais em instalações de gases especiais"

    - Indivíduo:
        nome: 3E.56
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Elementos móveis"

    - Indivíduo:
        nome: 3E.56.02
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Elementos para comunicação visual"

    - Indivíduo:
        nome: 3E.56.04
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Elementos de mobiliário"

    - Indivíduo:
        nome: 3E.56.06
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Equipamentos móveis conectados às instalações elétricas"

    - Indivíduo:
        nome: 3E.56.08
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Equipamentos móveis conectados às instalações hidráulicas"

    - Indivíduo:
        nome: 3E.58
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Elementos de automação"

    - Indivíduo:
        nome: 3E.58.02
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Elementos de automação predial"

    - Indivíduo:
        nome: 3E.58.04
        classe: NBR.E.Equipamento.Mobiliário
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Equipamento e Mobiliário"
          descrição: "Elementos de automação industrial"

    - Indivíduo:
        nome: 3E.60
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Elementos de sistemas de proteção a descargas atmosféricas"

    - Indivíduo:
        nome: 3E.60.02
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Elementos para a captação de descargas atmosféricas"

    - Indivíduo:
        nome: 3E.60.02.02
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Para-raios"

    - Indivíduo:
        nome: 3E.60.02.04
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Haste Franklin"

    - Indivíduo:
        nome: 3E.60.02.06
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Haste ionizante"

    - Indivíduo:
        nome: 3E.60.02.08
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Gaiola de Faraday"

    - Indivíduo:
        nome: 3E.60.04
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Elementos para descida de descargas atmosféricas"

    - Indivíduo:
        nome: 3E.60.04.02
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Condutor de interligação"

    - Indivíduo:
        nome: 3E.60.06
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Elementos para a conexão de aterramento da descarga atmosférica"

    - Indivíduo:
        nome: 3E.60.06.02
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Eletrodo para a conexão de aterramento da descarga atmosférica"

    - Indivíduo:
        nome: 3E.60.08
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Dispositivos para sistemas de proteção a descargas atmosféricas"

    - Indivíduo:
        nome: 3E.60.08.02
        classe: NBR.E.Descarga.Atmosférica
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Descargas atmosféricas"
          descrição: "Dispositivo de proteção contra surtos atmosféricos (dps-a)"

    - Indivíduo:
        nome: 3E.62
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de proteção a incêndio"

    - Indivíduo:
        nome: 3E.62.02
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para restrição ao surgimento e à propagação de incêndio"

    - Indivíduo:
        nome: 3E.62.02.02
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Compartimentação horizontal"

    - Indivíduo:
        nome: 3E.62.02.04
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Compartimentação vertical"

    - Indivíduo:
        nome: 3E.62.04
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para controle de crescimento e supressão de incêndio"

    - Indivíduo:
        nome: 3E.62.06
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de rede de gás para combate a incêndio"

    - Indivíduo:
        nome: 3E.62.08
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de rede de proteção por espuma"

    - Indivíduo:
        nome: 3E.62.10
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de rede de proteção por chuveiros"

    - Indivíduo:
        nome: 3E.62.10.02
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Válvula de governo e alarme (vga)"

    - Indivíduo:
        nome: 3E.62.10.04
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Câmara de retardo"

    - Indivíduo:
        nome: 3E.62.10.06
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Registro de recalque"

    - Indivíduo:
        nome: 3E.62.10.08
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Conexão de recalque"

    - Indivíduo:
        nome: 3E.62.10.10
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Dispositivo de recalque"

    - Indivíduo:
        nome: 3E.62.10.12
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Válvula redutora de pressão"

    - Indivíduo:
        nome: 3E.62.10.14
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Barrilete de chuveiro automático para incêndio"

    - Indivíduo:
        nome: 3E.62.10.16
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Prumada de chuveiro automático para incêndio"

    - Indivíduo:
        nome: 3E.62.10.18
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Ramal de chuveiro automático para incêndio"

    - Indivíduo:
        nome: 3E.62.10.20
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Terminal de chuveiro automático para incêndio"

    - Indivíduo:
        nome: 3E.62.12
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de detecção de incêndio"

    - Indivíduo:
        nome: 3E.62.14
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de alerta de incêndio"

    - Indivíduo:
        nome: 3E.62.16
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de acesso e facilidade para operações de socorro"

    - Indivíduo:
        nome: 3E.62.18
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de proteção estrutural em situações de incêndio"

    - Indivíduo:
        nome: 3E.62.20
        classe: NBR.E.Combate.Incêndio
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de controle de fumaça e gases"

    - Indivíduo:
        nome: 3E.64
        classe: NBR.E.Segurança
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos de segurança patrimonial"

    - Indivíduo:
        nome: 3E.64.02
        classe: NBR.E.Segurança
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para monitoramento por câmeras"

    - Indivíduo:
        nome: 3E.64.04
        classe: NBR.E.Segurança
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para monitoramento de presença"

    - Indivíduo:
        nome: 3E.64.06
        classe: NBR.E.Segurança
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para alertas sonoros"

    - Indivíduo:
        nome: 3E.64.08
        classe: NBR.E.Segurança
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para comunicação de ocorrência"

    - Indivíduo:
        nome: 3E.64.10
        classe: NBR.E.Segurança
        Fatos:
          é.pertencente.a: "3E.Parte5"
          norma: "NBR 15.965"
          parte: "Parte 5"
          tema: "Elementos construtivos"
          subtema: "Segurança e Incêndio"
          descrição: "Elementos para controle de acesso"

---
