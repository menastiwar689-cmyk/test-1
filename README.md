## campos de la base de datos ##
estudiantes = []
def agrregar_estudiantes() :
    id = input ("add student id  : ")
    name  = input ("add  student name  : ")
    age = input ("add student age  : ")
    course = input ("add student course")
    active  = input (" el estudiante esta activo ?  y/n : ")
    estudiantes.append(id , name  , age ,course , active  )
## para editar u estudiante 
def editar_estudiante () :
    id = input (" Enter the ID of the student you wish to chane  : ")
    for i ,estudiante in enumerate(estudiante ):
        if estudiante [0]== id :
            print ("estudiante encontrado. dijite la nueva  informacion :")
            id = int(input ("id : "))
            name = (input("name  :"))
            age = int (input("age : "))
            course = input ("course :")
            active = input (" aactive ? y/n ").lower=="s"
            estudiante [i] =(id ,name , age , course , active )
            print ("¡ ESTUDIANTE REGISTRADO CON EXITO!")
            return
        print ("estuddiante no enconrado ")
#consultar un estudiante 
def consultar_estudiante() :
    id = input ("ingrese el id del estudiante deaseado a consultar : ")
    for estudiante in estudiante :
        if estudiante [0]== id :
            print("estudiante encontrado")
            print(f"id: {estudiante[0]}")
            print(f"name  : {estudiante[1]}")
            print(f"age : {estudiante[2]}") 
            print(f"course : {estudiante[ 3]}")
            print(f"active : {"y" if estudiante [4] else "n"}")
            return
        print (" estudiante no encontrado ")
#mostrar estudiantes 
def mostrar_estudiantes ():
    if not estudiantes :
        print (" no hay estudiantes registrados ")
    else :
        for estudiante in estudiantes :
            (f" id :{estudiante[0]}- name:{estudiante[1]}- age : {estudiante[2]}-course : {estudiante[3]} -active : {"y" if estudiante[4] else "n"} ")
#mostrar el menu 
def main ():
    while True:
        print (" \n *MENU* :")
        print ("1. add ")
        print ("2. edit")
        print ("3. consult")
        print ("4. show")
        print ("5. exit")
        opcion =input (" enter a option  : " )  
        if opcion ==  "1" :
            agrregar_estudiantes()
        elif opcion == "2" : 
            editar_estudiante()
        elif opcion == "3" : 
            consultar_estudiante ()
        elif opcion == "4" :
            mostrar_estudiantes ()
        else :
            opcion == "5" 
            print ("acabas de salir ")
            break
        print (" opcion invalida , intente denuevo ")
if __name__ == "__main__" :
    main()
