def iniciar_aventura():
    print("-----------------------------------")
    print("       SCOTT PILGRIM: EL JUEGO      ")
    print("-----------------------------------")
    print("          _.-'-._              ")
    print("         /       \\             ")
    print("        |  0   0  |            ")
    print("         \\   ^   /             ")
    print("          '-._.-'              ")
    print("         ( Scott )             ")
    print("-----------------------------------")

    nombre_jugador = input("¿Cuál es tu nombre de jugador? ")
    print(f"\n¡Bienvenido, {nombre_jugador}!")
    print("Estás en un concierto con tu banda, Sex Bob-omb.")
    print("¡Pero de repente! ¡Aparece un villano!")
    print("")
    
    # Dibujo del jefe
    print("        _.-'-----'-._         ")
    print("       /             \\        ")
    print("      |   X     X   |       ")
    print("       \\     O     /        ")
    print("        '-._______.-'        ")
    print("      ( Matthew Patel )      ")
    print("")

    print("Matthew Patel: '¡Scott Pilgrim, prepárate para perder!'")
    print("Tienes que pelear para ganar el amor de Ramona Flowers.")

    # Variables de vida 
    vida_scott = 3
    vida_patel = 3

    print(f"\n--- ¡LA BATALLA COMIENZA! ---")
    print(f"VIDA DE SCOTT: {vida_scott} corazones")
    print(f"VIDA DE MATTHEW: {vida_patel} corazones")

    while vida_scott > 0 and vida_patel > 0:
        print("\n¿Qué quieres hacer?")
        print("1. Golpear a Matthew")
        print("2. Tocar la guitarra muy fuerte")
        print("3. Intentar esquivar")
        
        accion = input("Elige 1, 2 o 3: ")

        if accion == "1":
            print("¡POW! Le diste un golpe. Matthew pierde 1 corazón.")
            vida_patel = vida_patel - 1 
        elif accion == "2":
            print("¡GUITARRAZO! Hace mucho ruido. Matthew se aturde y pierde 1 corazón.")
            vida_patel -= 1
        elif accion == "3":
            print("¡WHOOSH! Esquivaste, pero Matthew te lanzó un hechizo débil. Pierdes 0 corazones. (¡Uff!)")
            # vida_scott = vida_scott - 0  # No resta nada
        else:
            print("¡OH NO! Te equivocaste de botón y Matthew te golpeó. Pierdes 1 corazón.")
            vida_scott -= 1 # Matthew contraataca más fuerte

        # Matthew Patel siempre ataca si no ha sido derrotado
        if vida_patel > 0:
            print("Matthew Patel: '¡Ja! ¡Ahora es mi turno!'")
            print("Matthew te lanza un rayo. Pierdes 1 corazón.")
            vida_scott = vida_scott - 1
        
        print(f"\n--- ESTADO ACTUAL ---")
        print(f"VIDA DE SCOTT: {vida_scott} corazones")
        print(f"VIDA DE MATTHEW: {vida_patel} corazones")
        
        # Un dibujo simple para cada turno
        if vida_scott > 0:
            print("  ('-')  ") # Scott feliz/neutral
        else:
            print("  (X_X)  ") # Scott derrotado
        
        if vida_patel > 0:
            print("  (-_-)  ") # Matthew pensando
        else:
            print("  (O_O)  ") # Matthew sorprendido/derrotado

    # Final del juego
    print("\n--- ¡FIN DE LA BATALLA! ---")

    if vida_scott > 0:
        print("¡LO LOGRASTE! ¡Venciste a Matthew Patel!")
        print(f"¡{nombre_jugador}, ganaste 2.50 dólares y un paso más cerca de Ramona!")
        print("    (^_^) ")
        print("   /|||\\")
        print("    / \\")
    else:
        print("¡OH NO! Matthew Patel te ha derrotado.")
        print(f"¡{nombre_jugador}, GAME OVER! Intenta de nuevo.")
        print("    (X_X) ")
        print("   /|||\\")
        print("    / \\")

# ¡A jugar!
iniciar_aventura()
