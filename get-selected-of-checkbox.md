//获取选中的投票选项

`function checkCodeAndVote(){

	checkcode(function(result){

		if (result.code == 200) {

			votethis();

		}else{

			alert(result.msg);

		}

	});

}`