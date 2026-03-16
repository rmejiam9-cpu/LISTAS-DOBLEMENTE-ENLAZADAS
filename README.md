# LISTAS-DOBLEMENTE-ENLAZADAS
EN ESTA PARTE MOSTRAREMOS UN CODIGO REFERENTE A LAS LISTAS DDOBLEMENTE ENLAZADAS PRESENTADAS LOS CUALES YA SE MOSTRARON ENEL DOCUMENTO WORD
#RUDY ROLANDO MEJIA MARROQUIN

class Nodo:
    def __init__(self, dato):
        self.dato = dato
        self.prev = None
        self.next = None


class ListaDoble:
    def __init__(self):
        self.head = None
        self.tail = None

    # Insertar al inicio
    def insertar_inicio(self, x):
        n = Nodo(x)
        n.next = self.head
        if self.head:
            self.head.prev = n
        else:
            self.tail = n
        self.head = n

    # Insertar al final
    def insertar_final(self, x):
        n = Nodo(x)
        n.prev = self.tail
        if self.tail:
            self.tail.next = n
        else:
            self.head = n
        self.tail = n

    # Mostrar de forma normal
    def mostrar_normal(self):
        temp = self.head
        while temp:
            print(temp.dato, end=" ")
            temp = temp.next
        print()

    # Mostrar de forma inversa
    def mostrar_inverso(self):
        temp = self.tail
        while temp:
            print(temp.dato, end=" ")
            temp = temp.prev
        print()

    # Eliminar un nodo por valor
    def eliminar(self, x):
        temp = self.head
        while temp and temp.dato != x:
            temp = temp.next

        if not temp:
            return  # no existe

        if temp.prev:
            temp.prev.next = temp.next
        else:
            self.head = temp.next

        if temp.next:
            temp.next.prev = temp.prev
        else:
            self.tail = temp.prev

    # Insertar en una posición (1 = inicio)
    def insertar_pos(self, pos, x):
        if pos == 1:
            self.insertar_inicio(x)
            return

        temp = self.head
        contador = 1

        while temp and contador < pos - 1:
            temp = temp.next
            contador += 1

        if not temp:
            return

        n = Nodo(x)
        n.next = temp.next
        n.prev = temp

        if temp.next:
            temp.next.prev = n
        else:
            self.tail = n

        temp.next = n

    # Modificar una posición
    def modificar_pos(self, pos, nuevo):
        temp = self.head
        contador = 1

        while temp and contador < pos:
            temp = temp.next
            contador += 1

        if temp:
            temp.dato = nuevo

    # Insertar después de un elemento
    def insertar_despues(self, buscado, x):
        temp = self.head
        while temp and temp.dato != buscado:
            temp = temp.next

        if not temp:
            return

        n = Nodo(x)
        n.next = temp.next
        n.prev = temp

        if temp.next:
            temp.next.prev = n
        else:
            self.tail = n

        temp.next = n

    # Ordenar ascendente
    def ordenar_asc(self):
        i = self.head
        while i:
            j = i.next
            while j:
                if i.dato > j.dato:
                    i.dato, j.dato = j.dato, i.dato
                j = j.next
            i = i.next

    # Ordenar descendente
    def ordenar_desc(self):
        i = self.head
        while i:
            j = i.next
            while j:
                if i.dato < j.dato:
                    i.dato, j.dato = j.dato, i.dato
                j = j.next
            i = i.next

    # Suma total de los nodos
    def sumar(self):
        total = 0
        temp = self.head
        while temp:
            total += temp.dato
            temp = temp.next
        return total


# -------------------------------
# PROGRAMA DE PRUEBA SÚPER SIMPLE
# -------------------------------
lista = ListaDoble()

lista.insertar_inicio(5)
lista.insertar_final(10)
lista.insertar_final(20)
lista.insertar_inicio(1)

print("Normal:")
lista.mostrar_normal()

print("Inverso:")
lista.mostrar_inverso()

lista.insertar_pos(2, 99)
print("Insertar en pos 2:")
lista.mostrar_normal()

lista.modificar_pos(3, 50)
print("Modificar pos 3:")
lista.mostrar_normal()

lista.insertar_despues(10, 77)
print("Insertar después de 10:")
lista.mostrar_normal()

print("Orden Asc:")
lista.ordenar_asc()
lista.mostrar_normal()

print("Orden Desc:")
lista.ordenar_desc()
lista.mostrar_normal()

print("Suma total:", lista.sumar())

lista.eliminar(20)
print("Eliminar 20:")
lista.mostrar_normal()
