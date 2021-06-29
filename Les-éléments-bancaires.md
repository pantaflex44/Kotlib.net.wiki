var me = new Identity(name: "Ma carte d'identité")
{
    Address = "1 rue des mimosas, 12345 Borne",
    Forname = "Christophe",
    Lastname = "Lemoine",
    Mail = "pantaflex@tuta.io",
    Note = "Born to be code",
    Phone = "0102030405",
    Url = "https://pantaflex44.me"
};

var wallet = new Wallet(name: "Mon portefeuille d'espèces",
                        owner: me)
{
	InitialAmount = 10d,
	Note = "Le fond de ma poche",
	Owner = me,
	Operations = OperationList.Empty,
	Paytypes = PaytypeList.Empty,
	Electronic = false
};