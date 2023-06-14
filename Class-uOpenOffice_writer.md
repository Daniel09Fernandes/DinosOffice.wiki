# Manual da Classe TOpenOffice_writer

Este manual fornece informações detalhadas sobre a classe TOpenOffice_writer do Delphi OpenOffice Library. A classe TOpenOffice_writer é uma classe especializada para interação básica com o LibreOffice Writer, permitindo leitura e escrita de dados. Esta classe herda da classe TOpenOffice e foi projetada para trabalhar especificamente com o Writer.

***

### Índice
1. Sobre a Classe
2. Métodos
3. Utilização
4. Exemplos de Uso
5. Considerações Finais

***

### 1. Sobre a Classe
A classe TOpenOffice_writer é uma classe derivada da classe TOpenOffice e foi desenvolvida para facilitar a interação com o Calc. Ela fornece métodos e propriedades para iniciar o serviço do LibreOffice, manipular documentos e realizar operações de leitura e escrita no Calc.

### 2. Métodos
A classe TOpenOffice_writer possui os seguintes métodos:

procedure startDoc;

Inicia o serviço do LibreOffice e abre o documento.

function gotoEndOfSentence: TOpenOffice_writer;

Move o cursor para o final do documento.

function setValue(const aText: string): TOpenOffice_writer;

Define o valor de um texto a ser inserido no documento.

function getValue: string;

Obtém o valor do texto atualmente selecionado no documento.

**Utilizando a uOpenOfficeHelper**

function setUnderline(aUnderline: boolean): TOpenOffice_writer;

Define o sublinhado para linha.

function setBold(aBold: boolean): TOpenOffice_writer;

Define o negrito. 

function setFontHeight(aFontHeight: integer): TOpenOffice_writer;

Define o tamanho da fonte.

function setColorText(aColor: TOpenColor) : TOpenOffice_writer;

Define a cor do texto.

function setFontName(aFont : string): TOpenOffice_writer;

Define o nome da fonte.

### 3. Utilização
Para utilizar a classe TOpenOffice_writer, siga os passos abaixo:

Inclua a unidade uOpenOffice_writer no seu projeto.
Crie uma instância da classe TOpenOffice_writer.
Chame o método startDoc para iniciar o serviço do LibreOffice e abrir o documento.
Utilize os métodos da classe para manipular o documento.

4. Exemplos de Uso
Aqui estão alguns exemplos de uso da classe TOpenOffice_writer:

Inserir um texto no documento:

![image](https://github.com/Daniel09Fernandes/ComponentDinosOffice-OpenOffice/assets/29381329/b539b36a-0d99-4f15-b2db-5c8b026cdabe)


***


Obter o valor do texto atualmente selecionado no documento:

![image](https://github.com/Daniel09Fernandes/ComponentDinosOffice-OpenOffice/assets/29381329/e3cbec86-73fa-4b24-b7e6-9255d240f8a2)


***

### 5. Considerações Finais
A classe TOpenOffice_writer simplifica a interação com o Calc, fornecendo métodos convenientes para manipular documentos, inserir e obter valores de texto. Utilize esta classe em conjunto com a biblioteca Delphi OpenOffice para melhorar a integração do seu aplicativo com o LibreOffice Calc.

**Observação**: Certifique-se de consultar a documentação oficial da biblioteca Delphi OpenOffice para obter informações mais detalhadas sobre os recursos e funcionalidades da classe TOpenOffice_writer.


***
# TOpenOffice_writer Class Manual

This manual provides detailed information about the TOpenOffice_writer class of the Delphi OpenOffice Library. The TOpenOffice_writer class is a specialized class for basic interaction with Writer, allowing data reading and writing. This class inherits from the TOpenOffice class and is designed to work specifically with Writer.

***

### Table of Contents
1. About the Class
2. Methods
3. Usage
4. Usage Examples
5. Final Remarks

***

### 1. About the Class
The TOpenOffice_writer class is a derived class from the TOpenOffice class and was developed to facilitate interaction with Calc. It provides methods and properties to start the LibreOffice service, manipulate documents, and perform read and write operations in Calc.

### 2. Methods
The TOpenOffice_writer class has the following methods:

procedure startDoc;

Starts the LibreOffice service and opens the document.

function gotoEndOfSentence: TOpenOffice_writer;

Moves the cursor to the end of the document.

function setValue(const aText: string): TOpenOffice_writer;

Sets the value of a text to be inserted in the document.

function getValue: string;

Retrieves the value of the currently selected text in the document.

**uses uOpenOfficeHelper**

function setUnderline(aUnderline: boolean): TOpenOffice_writer;

Sets underline for line.

function setBold(aBold: boolean): TOpenOffice_writer;

Defines bold.

function setFontHeight(aFontHeight: integer): TOpenOffice_writer;

Sets the font size.

function setColorText(aColor: TOpenColor) : TOpenOffice_writer;

Sets the text color.

function setFontName(aFont : string): TOpenOffice_writer;

Sets the font name.

### 3. Usage
To use the TOpenOffice_writer class, follow the steps below:

Include the uOpenOffice_writer unit in your project.
Create an instance of the TOpenOffice_writer class.
Call the startDoc method to start the LibreOffice service and open the document.
Use the class methods to manipulate the document.

### 4. Usage Examples
Here are some usage examples of the TOpenOffice_writer class:

Inserting text into the document:

![image](https://github.com/Daniel09Fernandes/ComponentDinosOffice-OpenOffice/assets/29381329/9cb6f177-3157-4779-8e62-de91a5269975)


***


Retrieving the value of the currently selected text in the document:

![image](https://github.com/Daniel09Fernandes/ComponentDinosOffice-OpenOffice/assets/29381329/808520e6-a6df-4c02-9ca2-59be269aa7a6)


### 5. Final Remarks
The TOpenOffice_writer class simplifies interaction with Calc by providing convenient methods to manipulate documents and insert/retrieve text values. Use this class in conjunction with the Delphi OpenOffice library to enhance the integration of your application with LibreOffice Calc.

***

**Note**: Be sure to consult the official documentation of the Delphi OpenOffice library for more detailed information about the features and functionalities of the TOpenOffice_writer class.