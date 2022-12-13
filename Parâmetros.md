# Parâmetros #

**1. Eventos**
     
Os eventos são guardados em dicionarios com os dados nome, artista, data do evento, hora, e local:
    
    evento_1 = {'nome':'', 'artista':'', 'data':'', 'hora':'', 'local':''}

**2. Bancadas**
    
As bancadas são guardadas em dicionarios, e cada bancada(key) corresponde a um preço(item):~
    
    bancadas_1 = {'A':0,'B':0,'C':0,'D':0}

**3. Bilhetes**
    
Os bilhetes são guardados em uma lista, com a primeira letra a bancada e a segunda o numero do lugar:
    
    bilhetes_1 = ['A1','A2','A3','A4','A5','B1','B2','B3','B4','B5','C1','C2','C3','C4','C5','D1','D2','D3','D4','D5',]