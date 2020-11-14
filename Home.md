Nomes:
Luiz Eduardo Hackbart, 
Gustavo Luiz da Silva


Nomes Significativos

Tudo em nossos códigos tem um nome por isso é bom que demos bons nomes 

- Use nomes que revelem seu propósito 
Devemos dar nomes as variáveis funções e classes que sejam explicativos e revelem o que faz e para que serve sem precisar de comentários 
Variáveis como: count, n1 ou até d, devem ser evitadas, pois não dão a mínima ideia do que fazem ou de onde usa-las
Int count;
Int n1;

Podem ser citados como exemplo de bons nomes como:
Int tempoDecorridoEmDias;
String nomeDoCliente;
Ao ler já se percebe o propósito da variável e para que seve

Por exemplo tente ler e dizer para que serve esse código:
public List<int[]> getThem(){
		List<int[]> list1 = new ArrayList<int[]>();
		for (int[] x : theList)
			if (x[0] == 4)
				list1.add(x);
		return list1;
}

Difícil de dizer não é?

Mas se reformularmos esse código 

public List<Casa> getMarcarCasas (){
		List<Casa> marcarCasas = new arrayList<Casa>();
		for (Casa casa : tabuleiro())
			marcarCasas.add(casa);
		return marcarCasas;}
	}}}
Já é muito mais fácil de interpreta-lo.

É importante evitar usar palavras muito parecidas como ( parametroCidadeOrigen ) e ( parametroCidadeAtual ), pois hoje os ambientes de desenvolvimento contam com a facilidade da alto completar palavras, e se os nomes forem muito parecidos pode geral confusão no código.
É importante usar nomes pronunciáveis pois a programação é uma atividade social, por exemplo quando você estiver discutindo som um colega de trabelho sobre um código e falar a variável genymdhms(generetion, date, year, month, day, hour, minute e second) todos vão parecer idiotas enquanto discutem, e isso é evitado simplesmente com um nome melhor como generationTimestamp.
Usar nomes passíveis de busca por exemplo se tiver uma variável com o nome de ‘e’ seria mais difícil o entendimento do que se fosse um nome longo, por exemplo comparando os dos códigos a baixo 
for (int j = 0; j<34; j++) {
		s += (t[j]*4)/5;

int DiasReaisPorDiaIdeal = 4;
	const int DIAS_DE_TRABALHO_POR_SEMANA = 5;
	int sum = 0;
	for (int j=0; j < NÚMERO_DE_TAREFAS; J++) {
int diasTrabalhados = estimativaDeTarefa[j] * DiasReaisPorDiaIdeal;

	int semanasTrabalhados = (diasReais / DIAS_DE_TRABALHO_POR_SEMANA);
	sum += semanasDeTarefasReais;

	}

É um código que faz a mesma coisa não necessariamente é mais rápido ou mais fácil de ser feito, porem o entendimento do código por quem precisar lê-lo será muito mais fácil. 

Evite codificações no seu código, pois isso só trará problemas para outras pessoas que precisarem ler seu código.

Foi-se o tempo em que os programadores tinham que abreviar nome de variáveis por limitações de hardware, hoje temos o privilegio e a obrigação de criar bons nomes sem ter que economizar palavras.

	É comum de alguns programadores usar letras como nomes de variáveis, porque eles sabem o que essas letras significam, porem o ideal é você escrever um código que qualquer programador posa ler e não um código para mostrar que você tem boa memoria 

	Classes devem ter nomes com substantivos, como Cliente, Conta, AnaliseEndereco, deve-se evitar nomes como Gerente, Processador ou Info, e também deve-se evitar verbos.

private int Conta;
private String Cliente;

	Os nomes de métodos devem ter verbos como postaPagemento, excluirPagina, e seus métodos de acesso devem ter como prefixo get, set ou is.

public String getPostaPagamento() {
		return PostaPagemento;
	}

public void setPostaPagemento(String agencia) {
	this. PostaPagemento = agencia;

if (contracheque.isPostado())...


Porem se os construtores estiverem sobrecarregados, use métodos factory estáticos com nomes que descrevam os parâmetros, por exemplo:
	
Conplex funcrumPoint = Complex.FromRealNumber(23.0);


	
	Não use gírias ou piadas como nomes de variáveis, seja profissional e crie nomes com clareza, um nome que queira dizer exatamente o que faz. 

Selecione uma palavra por conceito 

	Escolha uma palavra por cada conceito abstrato e fique com ela, por exemplo se tiver os métodos pagar, recuperar e obter como métodos equivalentes de classes diferentes, como é que você vai saber qual método pertence a cada classe? Mesmo com o autocomplit te ajudando nisso podem haver confusão 

Deve-se evitar palavra iguais para dois propósitos, por exemplo, se temos muitas classes com add que criara um novo por meio da adição e concatenação de dois valores existentes, agora digamos que estamos criando uma nova classe que contenha um método que coloque seu único parâmetro em uma coleção, por conta da semântica ser diferente é mais adequado não usarmos add novamente e sim usar inserir ou adicionar.

O uso de nomes significativos é importante, usar nomes que façam parte do contexto para o leitor, ou até mesmo usar prefixos nos nomes, como lastName, street, ou com prefixo addLastName e addStreet


Aqui um exemplo de variáveis sem contexto 

private void printEstatisticasEncontradas(char candidato, int count){
		String numero;
		String verbo;
		String modificadorDePlural;
		if (count == 0) {
			numero = "no";
			verbo = "Existem";
			modificadorDePlural = "s";
		} else if (count == 1){
			numero = "1";
			verbo = "Existe";
			modificadorDePlural = "";
		} else {
			numero = Integer.toString(count);
			verbo = "Existem";
			modificadorDePlural = "s";
		}
		String mensagen = String.format("O %s %s %s%s", verbo, numero, candidato, modificadorDePlural);
		print(mensagen);
	}


Aqui um exemplo de variáveis com contexto

public class printEstatisticasEncontradas {
		private String numero; 
		private String verbo;
		private String modificadorDePlural;
		
	
	public String executar(char candidato, int count) {
		criarPartesDaMensagemDependenteDoPlural(count);
		return String.format("O %s %s %s%s" , verbo, numero, candidato, modificadorDePlural);
	}
	
	private void criarPartesDaMensagemDependenteDoPlural(int count) {  
			if (count == 0) {
				naoTemLetras();
			} else if (count == 1) {
				temUmaCarta();
			} else {
				existemMuitasletras(count) ;
			}
			  
		}
					
	private void existemMuitasletras(int count) {
		numero = Integer.toString (count);
		verbo = "Existem";
		modificadorDePlural = "s";
	}
	
	 
	private void temUmaCarta() {
		numero = "1";
		verbo = "Existe"; 
		modificadorDePlural = "";
	}
	
	private void naoTemLetras() { 
		numero = "no";
		verbo = "Existem";
		modificadorDePlural = "s";
		}

FUNÇÕES

A primeira regra para funções é que elas devem ser pequenas

Aqui quero dizer que blocos dentro de instruções if, else, while e outros devem ter apenas uma linha. Possivelmente uma chamada de função. Além de manter a função pequena, isso adiciona um valor significativo, pois a função chamada de dentro do bloco pode receber um nome descritivo. Isso também implica que as funções não devem ser grandes e ter estruturas alinhadas.  

Queremos que o código seja lido de cima para baixo, como uma narrativa. Desejamos que cada função seja seguida pelas outras no próximo nível de modo que possamos ler o programa descendo um nível de cada vez conforme percorremos a lista de funções. Chamamos isso de Regra Decrescente.

ESTRUTURA SWITCH

É difícil criar uma estrutura switch pequenas, pois mesmo uma com apenas dois cases é maior do que eu gostaria que fosse um bloco ou uma função. Também é difícil construir uma que fala apenas uma coisa. Por padrão, as estruturas switch sempre fazem N coisas. Infelizmente, nem sempre conseguimos evitar o uso do switch

USE NOMES DESCRITIVOS

Pois descreve o que a função faz
Não tenha medo de criar nomes extensos, pois eles são melhores do que um pequeno e enigmático. Um nome longo e descritivo é melhor do que um comentário extenso e descritivo. Use uma convenção de nomenclatura que possibilite uma fácil leitura de nomes de funções com várias palavras e, então, use estas para dar à função um nome que explique o que ela faz.

PARÂMETROS DE FUNÇÕES
A quantidade ideal de parâmetros para uma função é zero (nulo). Depois vem um, seguido de dois (díade). Sempre que possível devem-se evitar três parâmetros (tríade). Para mais de três deve-se ter um motivo muito especial. Parâmetros são complicados. Eles requerem bastante conceito.


PARÂMETROS LÓGICOS

Esses parâmetros são feios. Passar um booleano para uma função certamente é uma prática honível, pois ele complica imediatamente a assinatura do método, mostrando explicitamente que a função faz mais de uma coisa. Ela faz uma coisa se o valor for verdadeiro, e outra se for falso!

EVITE EFEITOS COLATERAIS

Efeitos colaterais são mentiras. Sua função promete fazer apenas uma coisa, mas ela também faz outras coisas escondida. Às vezes, ela fará alterações inesperadas nas variáveis de sua própria classe. As vezes, ela adicionará as variáveis aos parâmetros passados à função ou às globais do sistema. Em ambos os casos elas são "verdades" enganosas e prejudiciais, que geralmente resultam em acoplamentos temporários estranhos e dependências.

EVITE REPETIÇÕES

A duplicação é um problema, pois ela amontoa o código e serão necessárias quatro modificações se o algoritmo mudar. Além de serem quatro oportunidades
para a omissão de um erro.
A duplicação pode ser a raiz de todo o mal no software. Muitos princípios e práticas têm sido criados com a finalidade de controlá-la ou eliminá-la.

CONCLUSAO
Cada sistema é construído a partir de uma linguagem específica a um domínio desenvolvida por programadores para descrever o sistema. As funções são os verbos dessa linguagem, e classes os substantivos. Isso não é um tipo de retomada da antiga noção de que substantivos e verbos nos requerimentos de um documento sejam os primeiros palpites das classes e funções de um sistema. Mas sim uma verdade muito mais antiga. A arte de programar é, e sempre foi, a arte do projeto de linguagem.


EXEMPLOS  
Forma Não correta
func main(){
StringSQL = "SELECT CODIGO_VEI FROM TB_VEICULO "
StringSQL += " WHERE TRANSP_VEI= " + codigo
 result := SQLICampo(StringSQL)
if result = 1 {
    retunr "Veiculo X pertence a transportadora Y"
      } 
if result = 2{
    return "Veiculo Y pertance a transportadora X"
  } 
if result = 3 {
return "O veiculo não pertence a nenhuma transportadora"
    } else {
   return ""
}
}
Forma mais correta
func main(){
    Veiculo := CarregarCodigoVeiculo(1)
    if codigoVeiculo = 1 {
        retunr "Veiculo X pertence a transportadora Y"
    } 
    if codigoVeiculo = 2{
        return "Veiculo Y pertance a transportadora X"
    }  
    if codigoVeiculo = 3 {
        return "O veiculo não pertence a nenhuma transportadora"
    } else {
       return "
}

func CarregarCodigoVeiculo(codigo int) int{

    codigo := CarSQL("CODIGO_VEI","TB_VEICULO","TRANSP_VEI",codigo)
    return codigo
}

func CarSQL(campo string, tabela string, campoFiltro string,filtro int) {
    
    StringSQL := "SELECT "+ campo +" FROM " + tabela + "
    StringSQL += " WHERE " + campoFiltro " + " = " + filtro

    retunr SQLXCampo(StrngSQL)
}

Função com o nome Errado  CarregarCodigoVeiculo seria o mais correto
func CarCodVeic(Transportadora int) int{ 
var (
     StringSQL string
)   
    StringSQL = "SELECT CODIGO_VEI FROM TB_VEICULO "
    StringSQL += " WHERE TRANSP_VEI= " + codigo 

result := SQLICampo(StringSQL)
    
return result 
}

