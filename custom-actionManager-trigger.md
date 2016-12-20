

`
var box1 = BABYLON.Mesh.CreateBox("box", 1.0, scene);

box1.actionManager = new BABYLON.ActionManager(this.scene);

        box1.actionManager.registerAction(new BABYLON.ExecuteCodeAction("trigger", function () {
            //alert('player clicked');
            console.log("trigger!");
        }));


        box1.actionManager.processTrigger("trigger",()=>{});

        setInterval(()=> {
            box1.actionManager.processTrigger("trigger",()=>{});
        },8000);


`