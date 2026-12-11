# dev-web

falta criar: casousoraca.py, viewsraca.py, raca/lista.html e raca/form.html

1) ta dando erro quand roda no jazzmin que ta em INSTALLED_APPS (settings.py linha 34), mas o README só manda instalar Django e pillow
	- pip install Django pillow django-jazzmin
	- apagar a linha  "jazzmin",  do INSTALLED_APPS (tem que ver se não precisa - acho que se tem é pq precisa)

2) não tem a pasta adocato/migrations/ ai o "makemigrations" sem argumento não gera nada
	- python manage.py makemigrations adocato (deixar p fazer depois de corrigir os modelos)

3) adocato/services/__init__.py importa ".casousoraca" mas não tem esse arquivo (casousoraca.py)
	- criar adocato/services/casousoraca.py 

4) tem {% url 'adocato:listar_racas' %} em base.html mas não existe essa url
	- criar as urls de raças 

5) no settings.py tem LOGIN_URL = 'login' apontando p a url "login" do
     django.contrib.auth que usa registration/login.html de template (não existe)
     	- TROCAR:
     	LOGIN_URL = 'login'
        LOGIN_REDIRECT_URL = 'index'
        LOGOUT_REDIRECT_URL = 'login'
         
        - POR:
        LOGIN_URL = 'adocato:login'
        LOGIN_REDIRECT_URL = 'adocato:index'
        LOGOUT_REDIRECT_URL = 'adocato:login'

6) adocato/views/viewsgatos.py - ListarGatosView.get_queryset usa nome e raca_nome que não tão definidos
	- TROCAR:
	def get_queryset(self):
	
	- POR:
        def get_queryset(self):
        	nome = self.request.GET.get('nome')
                raca_nome = self.request.GET.get('raca')

7) viewsgatos.py - ListarGatosDisponiveisView usa o template 'adocato/gato/lista_disponiveis.html' (não existe)
	- TROCAR:
	template_name = 'adocato/gato/lista_disponiveis.html'
	
	- POR:
	template_name = 'adocato/gato/lista.html'

8) Documento não tem campo "arquivo" mas um monte de arquivo q usa documento.arquivo
	- TROCAR:
	descricao = models.CharField(max_length=255, blank=True, null=True, verbose_name="Descrição")
	
	- POR:
	arquivo = models.FileField(upload_to='documentos/', verbose_name="Arquivo")
	descricao = models.CharField(max_length=255, blank=True, null=True, verbose_name="Descrição")

9) Documento.clean():
	- len(self.descricao) se a descrição for none dá erro
	- TROCAR:
	if len(self.descricao) < 3:
	
	POR:
	if self.descricao and len(self.descricao) < 3:
	
	- self.arquivo.name dá erro se não tiver arquivo
	TROCAR:
	if not self.arquivo.name.lower().endswith
	
	POR:
	if self.arquivo and not self.arquivo.name.lower().endswith

10) Gato.clean():
	- erros="O gato deve ter uma raça associada." ta sobrescrevendo o dicionário de erros com uma string (perde os outros erros)
	- TROCAR:
	erros="O gato deve ter uma raça associada."
	
	- POR:
	erros['raca']="O gato deve ter uma raça associada."
	
	- if not self.raca não consegue acessar a raça, usar if not self.raca_id

11) Adotante.clean():
     - telefone ta opcional mas len(self.telefone) quebra com none 
     TROCAR:
     if len(self.telefone) < 10 or len(self.telefone) > 15:
       
     POR:
     if self.telefone and (len(self.telefone) < 10 or len(self.telefone) > 15):
     
     - trocar "if self.dataNascimento > date.today()" por elif pq se a data for none ainda executa e depois dá erro
     - TROCAR:
     if self.dataNascimento > date.today():
     	erros['dataNascimento'] = "A data de nascimento não pode ser no futuro."
     
     - POR:
     elif self.dataNascimento > date.today():
     	erros['dataNascimento'] = "A data de nascimento não pode ser no futuro."

12) Raca.clean(): len(self.nome) dá erro com none e aceita espaço
	- TROCAR: if len(self.nome) < 3:
	
	- POR:
	if not self.nome or len(self.nome.strip()) < 3: (classe Raca)

!! MIGRAR DEPOIS DESSAS MUDANÇAS NOS MODLEOS:
	python manage.py makemigrations adocato
	python manage.py migrate


13) avaliação sempre reprova
	- viewssolicitacao.py, AvaliarSolicitacaoView.post:
		novo_status = 'Aprovado' if decisao == 'aprovar' else 'Reprovado'
		
	- no serviço ta comparando com 'Aprovada' e os choices do modelo são 'Aprovada' e 'Reprovada'
	- TROCAR:
	novo_status = 'Aprovado' if decisao == 'aprovar' else 'Reprovado'
	
	- POR:
	novo_status = 'Aprovada' if decisao == 'aprovar' else 'Reprovada'

14) EditarSolicitacaoView usa 'Reprovado':
	- TROCAR: 
	['Em_Edicao', 'Reprovado', 'Em_Recurso']
	
	- POR:
	['Em_Edicao', 'Em_Recurso']

15) CoordenadorCadastroView.post passa um ValidationError p a função processar_mensagem(), que só aceita string e lista oq dá ValueError e "except Exception" dai mostra "Erro ao cadastrar coordenador" mesmo tendo cadastrado
	- TROCAR: 
	ValidationError(f"Coordenador {coordenador.nome} cadastrado com sucesso!")
	
	- POR:
	f"Coordenador {coordenador.nome} cadastrado com sucesso!"

17) GatoDetalhesView coloca 'solicitacao_existente' no contexto, mas o template gato_detalhes.html usa 'tem_solicitacao_ativa' e 'solicitacao_ativa' -> o botão "Continuar Solicitação" não aparece
       - TROCAR:
       if solicitacao_existente:
       context['solicitacao_existente'] = solicitacao_existente
       	
       - POR:
       if solicitacao_existente:
       	context['solicitacao_existente'] = solicitacao_existente
        context['solicitacao_ativa'] = solicitacao_existente
        context['tem_solicitacao_ativa'] = solicitacao_existente.status in ['Em_Edicao', 'Em_Analise', 'Em_Recurso']

18) SolicitacoesPendentesView.get_context_data:
     - status padrão 'Pendente' não existe nos choices
     - template pendentes.html usa 'solicitacoes_atrasadas', que não é enviada
       TROCAR:
       context['status_filtro'] = self.request.GET.get('status', 'Pendente')
       
       POR:
       context['status_filtro'] = self.request.GET.get('status', 'Em_Analise')
       context['solicitacoes_atrasadas'] = CasoUsoSolicitacao.buscar_solicitacoes_atrasadas()

19) casousosolicitacao.py - impetrar_recurso ta vazio e os decoradores tão na ordem invertida (@transaction.atomic antes de @staticmethod)

20) casousogato.py - atualizar_gato tá sem @staticmethod
	- Adicionar "@staticmethod" na linha acima de "def atualizar_gato("

21) CoordenadorListView não tem controle nenhum (qualquer usuario consegue acessar)
	- TROCAR: 
	class CoordenadorListView(TemplateView):
	
	- POR:
	class CoordenadorListView(LoginRequiredMixin, PerfilAdministradorMixin, TemplateView):

25) coordenador/edit.html (linha 18):
       TROCAR:
       {% url 'adocato:coordenador_edit' coordenador.id %}
       
       POR:
       {% url 'adocato:atualizar_coordenador' coordenador.id %}

26) coordenador/form.html (linha 22):
       TROCAR:
       {% url 'adocato:coordenador_cadastro' %}
       
       POR:
       {% url 'adocato:cadastrar_coordenador' %}

27) solicitacao/gato_detalhes.html e solicitacao/gatos_disponiveis.html:
       TROCAR:
       'adocato:adotante_registro'
       
       POR:
       'adocato:cadastrar_adotante'

28) solicitacao/detalhes.html usa status no masculino ('Reprovado', 'Aprovado', 'Pendente') que não existem
	- TROCAR: 
	solicitacao.status == 'Reprovado' and not solicitacao.recurso
	
	- POR:
	solicitacao.status == 'Reprovada' and not solicitacao.recurso
	
	- Trocar tb 'Aprovado'->'Aprovada', 'Pendente'->'Em_Analise')
    

29) solicitacao/detalhes.html: o textarea do recurso tem name="recurso", mas o RecursoForm usa o campo "motivo" 
       - TROCAR
       <textarea name="recurso"
       
       - POR
       <textarea name="motivo"

30) gato/lista.html: tem a coluna "Foto" no cabeçalho mas não tem na tabela 
       - TROCAR:
                       <tr>

                           <td>{{ gato.nome }}</td>
                           
       - POR:
                       <tr>
                           <td>{% if gato.foto %}<figure class="image is-48x48"><img src="{{ gato.foto.url }}" alt="{{ gato.nome }}"></figure>{% endif %}</td>
                           <td>{{ gato.nome }}</td>
