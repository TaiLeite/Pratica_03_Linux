# Atividade Prática 03 
## Prática de Comandos no Linux (Bash) 

1. Comandos básicos
•	ls → lista arquivos e diretórios.
•	cd → muda de diretorio.
•	pwd → mostra diretório atual.
•	clear → limpa a tela.
•	echo "Novo exercício" → imprime mensagem.
•	cat arquivo.txt → mostra conteúdo de arquivo.
•	cp text.txt → copia arquivo.
•	mv antigo.txt novo_nome.txt → move ou renomeia arquivo.
•	rm arquivo.txt → remove arquivo.
•	mkdir nova_pasta → cria pasta.
•	rmdir nova_pasta → remove pasta vazia.

2. Manipulação de diretórios e arquivos
  2.1 Crie a seguinte estrutura no diretório pessoal do usuário:
cd ~
mkdir ~/ExerciciosSO
mkdir ~/ExerciciosSO/Docs
•	Use caminho relativo para criar Imagens e Scripts.
cd ~/ExerciciosSO
mkdir Imagens
mkdir Scripts
 
  2.2 Dentro de Docs, crie um arquivo texto.txt 
cd ~/ExerciciosSO/Docs
echo "Sistemas Operacionais - Aula Prática" > texto.txt
  2.3	Copiar texto.txt para Scripts
•	caminho absoluto:
cp ~/ExerciciosSO/Docs/texto.txt ~/ExerciciosSO/Scripts/
•	caminho relativo:
cd~/ExercicioSO/Docs
cp texto.txt ../Scripts/
  2.4	 Mova o arquivo para a pasta Imagens.
mv ../Scripts/texto.txt ../Imagens
  2.5	 Renomeie texto.txt para aula.txt dentro de Imagens.
mv texto.txt aula.txt

3. Criação de Scripts .sh
  3.1	Crie o arquivo meu_script.sh em Scripts:
cd ~/ExerciciosSO/Scripts
nano meu_script.sh
#!/bin/bash
date
ls ~/ExerciciosSO/Docs > saida.txt
echo "Fim da execução do script" >> saida.txt
  3.2	 Dar permissão de execução
chmod +x meu_script.sh
  3.3	Crie backup.sh
Nano backup.sh
#!/bin/bash
mkdir -p ~/ExerciciosSO/Backup
cp ~/ExerciciosSO/Docs/*.txt ~/ExerciciosSO/Backup/
{
echo "Backup executado em: $(date)" 
echo “Arquivos copiados:”
ls ~/ExerciciosSO/Backup/*.txt
} > ~/ExerciciosSO/Backup/backup_log.txt
Dar permissão de execução
chmod +x backup.sh

4. Redirecionamento e canalização
  4.1 Ordenar:
Cd ~/ExercicioSO/Docs
Echo -e “Novo exercício em Linux.\nLinux versus Windows.\n Comandos cmd.\nSistema Operacional.\nTrabalho de SO”
sort < entrada.txt > ordenado.txt
   4.2 Listar todos os .txt:
find . -name "*.txt"
   4.3 Listar arquivos e filtrar contenham a palavra aula:
ls -R | grep aula

5. Comandos de rede
•	ifconfig ou ip addr show → mostra IP.
•	ping -c 4 www.google.com → testa conectividade.
•	traceroute www.google.com → exibe a rota.
•	netstat -tunlp ou ss -tunlp → lista conexões ativas.
•	scp arquivo.txt usuario@servidor:/home/usuario/ → copia arquivo remoto via SSH.

6. Problemas para resolver
1.	Acessar Docs:
Relativo:
cd ../Docs
Absoluto:
cd ~/ExerciciosSO/Docs
2.	O arquivo ~/ExerciciosSO/Docs/texto.txt deve ser copiado para Backup.
Absoluto:
cp ~/ExerciciosSO/Docs/texto.txt ~/ExerciciosSO/Backup
Relativo:
cp texto.txt ../Backup
3.	Renomear aula.txt para aula_final.txt:
mv aula.txt aula_final.txt
4.	Arquivo relatorio.txt vazio pode ser por:
Diretório atual não tinha arquivos.
Usuário não tinha permissão de escrita.
5.	Diferenças:
 > → Cria um arquivo novo ou substitui todo o conteúdo de um arquivo existente.
 >> → Apenas acrescenta novos dados no final do arquivo.
Caminho absoluto → começa da raiz do sistema
Caminho relativo → depende do diretório atual.
ping → testa se um host responde.
traceroute → mostra o caminho completo que o pacote percorre até o destino.
