Welcome to the aaaaaaaaaaaawe wiki!

srec=open("srec.txt", "r")
lines = srec.readlines()
print(lines)
for i in lines:
    # print(i)
    if i[:2] == "S0":
        print('null')
    if i[:2] == "S5":
        print('null')
    if i[:2] == "S7":
        print('null')
    if i[:2] == "S8":
        print('null')
    if i[:2] == "S9":
        print('null')
        file.close()

    if i[:2] == "S1":
        s = 8
        e = len(i)-3
        data = i[s:e]
        print(data)
        file = open("datasrec.txt", "a+")
        file.write(data)
    if i[:2] == "S2":
        s = 10
        e = len(i)-3
        data = i[s:e]
        print('data')

        file = open("datasrec.txt", "w")
        file.write(data)

    if i[:2] == "S3":
        s = 12
        e = len(i)-3
        data = i[s:e]
        print('data')
        file = open("datasrec.txt", "w")
        file.write(data)


S00600004844521B
S1130000285F245F2212226A000424290008237C2A
S11300100002000800082629001853812341001813
S113002041E900084E42234300182342000824A952
S107003000144ED492
S5030004F8
S9030000FC

285F245F2212226A000424290008237C0002000800082629001853812341001841E900084E42234300182342000824A900144ED4

        key = '2b7e151628aed2a6abf7158809cf4f3c'.decode('hex')
        plaintext = '285F245F2212226A000424290008237C0002000800082629001853812341001841E900084E42234300182342000824A900144ED4'.decode(
        'hex')
        cipher = AES.new(key, AES.MODE_CMAC)
        cout = cipher.encrypt(plaintext).encode('hex')
        file = open("datasrec.txt", "w")
        file.write(cout)
        file.close()


