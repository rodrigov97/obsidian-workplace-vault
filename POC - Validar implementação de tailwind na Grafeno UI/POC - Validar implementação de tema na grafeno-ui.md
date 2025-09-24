https://grafeno.atlassian.net/browse/FNT-91

#### Descrição
Validar implementação de tema na grafeno-ui

## Análises

#### Aplicação de temas
Aplicar algo análogo ao ThemeProvider

#### Cenário 1

#### Versões
**Node:**  22.14.0
**Next.js:** 15.3.2
**Tailwind:** 4

Aplicação de temas através da ferramenta @theme do próprio **Tailwind** para que os nomes e valores sejam mapeados diretamente nas **utilities classes** da lib

- Valores definidos de acordo com as cores tema da aplicação
```
@use 'tailwindcss' as *;

@theme {
  --color-brand-primary-pure: #FF7C1E;
  --color-brand-primary-light: #FCF4E7;
  --color-brand-primary-medium: #EE6214;
  --color-brand-primary-dark: #DB4D10;
}
```

- Exemplo de utilização para estilizar um componente de botão, os valores `brand-primary-pure` e `text-neutral-high-pure` são as **utilities classes** geradas pelo Tailwind de acordo com os nomes que definimos.
```
.button {
  @apply flex items-center justify-center cursor-pointer px-[16] py-[8] bg-brand-primary-pure text-neutral-high-pure rounded-sm text-sm font-bold;
}
```

**Conclusão:** Não será possível implementar o tema da aplicação dessa forma pois para que as **utilities classes** funcionem corretamente, as cores devem ser definidas antes da build do projeto
e futuras alterações não serão possíveis de forma dinâmica.


#### Cenário 2

#### Versões
**Node:**  22.14.0
**Next.js:** 15.3.2
**Tailwind:** 4

Aplicação de temas através do arquivo de configurações **tailwind.config.ts** onde é possível customizar as cores e outros parâmetros do tema da aplicação, muito parecido com o anterior, porém só difere a maneira de definir os valores do tema.

![[Pasted image 20250521144914.png]]

**Conclusão:** Não será possível implementar o tema da aplicação dessa forma pelo mesmo motivo do cenário anterior, as cores devem ser definidas antes da build do projeto e futuras alterações não serão possíveis de forma dinâmica.

#### Cenário 3

#### Versões
**Node:** 20.0.0
**Next.js:** 13.5.6
**Reacti.js:** 18.0.0
**Tailwind:** 4.1.7

Aplicação de temas através de variáveis de ambiente customizadas sobrescrevendo o valor padrão definido na bilbioteca de componentes do Grafeno UI.
Ao definir na biblioteca, por exemplo, variáveis de cores base da aplicação, como no exemplo.

![[Pasted image 20250521145040.png]]
![[Pasted image 20250521145251.png]]

Ao utilizar a biblioteca de componentes em uma aplicação, no arquivo .css/.scss base, basta definir novos valores que irão sobrescrever os valores padrões

![[Pasted image 20250521145312.png]]
![[Pasted image 20250521145331.png]]

Dessa forma, é possível alterar não só as cores, mas qualquer propriedade de estilo que estiver obtendo seu valor de uma variável.

**Conclusão:** Para o que estamos procurando aplicar na biblioteca essa opção não se torna viável, pois ela não permite o dinamismo que temos hoje,
onde o usuário fornece um objeto com os parâmetros que ele deseja alterar e isso é refletido no componente, sem o uso de novas classes ou variáveis css.

#### Cenário 4

#### Versões
**Node:** 20.0.0
**Next.js:** 13.5.6
**Reacti.js:** 18.0.0
**Tailwind:** 4.1.7

Aplicação de temas através de vaiáveis de ambiente, mas dessa vez, o usuário da biblioteca não conseguirá alterá-las diretamente.
A biblioteca irá manter o cenário atual, onde o usuário passa um objeto com os parâmetros de estilo que serão alterados, por exemplo:

1. Tendo as seguintes variáveis de css:

![[Pasted image 20250521145040.png]]

2. Ao passarem um objeto como esse:

```
{
  colorBrandPrimaryPure: '#FF7C1E',
  colorBrandPrimaryLight: '#FCF4E7',
  colorBrandPrimaryMedium: '#EE6214',
  colorBrandPrimaryDark: '#DB4D10',
}
```

3. O **theme provider** será responsável por pegar os valores do objeto e definir nas variáveis correspondentes para que as alterações sejam refletidas na aplicação do usuário.

**Conclusão:** Essa forma de customização de temas se torna viável para o que desejamos implementar pois ela mantêm o dinamismo na hora de estilizar os componentes
sem alterar nada do lado do usuário, permitindo que, mesmo após as mudanças, não ocorra o risco de algum componente quebrar em aplicações que já utilizam a biblioteca.
E para que futuros usuários tenham uma maneira fácil e rápida de aplicar a customização que desejarem.
