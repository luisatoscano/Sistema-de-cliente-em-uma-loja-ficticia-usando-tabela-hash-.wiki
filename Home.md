Welcome to the Sistema-de-cliente-em-uma-loja-ficticia-usando-tabela-hash- wiki!

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//definir o tabanho da tabela com um nC:mero primo prC3ximo de 100 para diminuir o risco de colisC5es
#define tamanho_tabela 101
#define MAX_nome 50
#define MAX_telefone 20

//Armazenar o cliente
typedef struct Cliente {
	char nome[MAX_nome];
	char telefone[MAX_telefone];
	struct Cliente* next;
} Cliente;

//Tabela hash
Cliente* tabela[tamanho_tabela];

//FunC'aC5 hash
unsigned int hash(const char* nome) {
	unsigned int h = 0;
	while (*nome) {
		h = (h * 31 + *nome) % tamanho_tabela;
		nome++;
	}
	return h;
}

//Inserir o Cliente
void Inserir(const char* nome, const char* telefone) {
	unsigned int index = hash(nome);

	//Verificar se o cliente jC! existe, se sim, vai atualizar o telefone
	Cliente* atual = tabela[index];
	while (atual) {
		if (strcmp(atual->nome, nome) == 0) {
			strcpy(atual->telefone, telefone);
			printf("Telefone do cliente %s atualizado para %s. \n", nome, telefone);
			return;
		}
		atual = atual->next;
	}

	//Se nC#o existe,vai criar um novo nC3
	Cliente* novo = (Cliente*)malloc(sizeof(Cliente));
	if (!novo) {
		printf("Erro de alocaC'C#o de memC3ria. \n");
		return;
	}
	strcpy(novo->nome, nome);
	strcpy(novo->telefone, telefone);
	novo->next = tabela[index];
	tabela[index] = novo;

	printf("Cliente %s inserido com telefone %s. \n", nome, telefone);
}

//Buscar o cliente pelo nome
void buscar(const char* nome) {
	unsigned int index = hash(nome);
	Cliente* atual = tabela[index];

	while (atual) {
		if (strcmp(atual->nome, nome) == 0) {
			printf("Cliente encontrado: %s - Telefone: %s. \n", atual->nome, atual->telefone);
			return;
		}
		atual = atual->next;
	}
	printf("Cliente %s nC#o encontrado. \n", nome);
}

//Mostrar todos os Clientes
void mostrarTodos() {
	printf("\n--- Lista de Clientes ---\n");
	int vazio = 1;
	for (int i = 0; i < tamanho_tabela; i++) {
		Cliente* atual = tabela[i];
		while (atual) {
			printf("Nome: %-20s | Telefone: %s\n", atual->nome, atual->telefone);
			atual = atual->next;
			vazio = 0;
		}
	}
	if (vazio) {
		printf("Nenhum cliente cadastrado. \n");
	}
	printf("----------------------------\n");
}

//Liberar memC3ria da tabela
void LiberarTabela() {
	for (int i = 0; i < tamanho_tabela; i++) {
		Cliente* atual = tabela[i];
		while (atual) {
			Cliente* temp = atual;
			atual = atual->next;
			free(temp);
		}
	}
}


//Menu principal
int main() {
	int opcao;
	char nome[MAX_nome], telefone[MAX_telefone];

	do {
		printf("\n--- Sistema de Clientes da Loja ---\n");
		printf("1. Inserir cliente\n");
		printf("2. Buscar cliente\n");
		printf("3. Mostrar todos os clientes\n");
		printf("0. Sair\n");
		printf("Escolha: ");
		scanf("%d", &opcao);
		getchar();

		switch (opcao) {
		case 1:
			printf("Nome do cliente: ");
			fgets(nome, MAX_nome, stdin);
			nome[strcspn(nome, "\n")] = '\0';
			printf("Telefone: ");
			fgets(telefone, MAX_telefone, stdin);
			telefone[strcspn(telefone, "\n")] = '\0';
			Inserir(nome, telefone);
			break;

		case 2:
			printf("Nome do cliente a busca: ");
			fgets(nome, MAX_nome, stdin);
			nome[strcspn(nome, "\n")] = '\0';
			buscar(nome);
			break;

		case 3:
			mostrarTodos();
			break;

		case 0:
			LiberarTabela();
			printf("Saindo...\n");
			break;

		default:
			printf("OpC'C#o invC!lida!");
		}
	} while (opcao != 0);

	return 0;

}
