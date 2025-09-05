pipeline{
	agent any
	stages{
		stage("PrintCred"){
			steps{
				withCredentials([usernamePassword(credentialsId: 'MGREMAIL', passwordVariable: 'emailpasswd', usernameVariable: 'email')]) {
                   sh """
				      echo ${email}
					  echo ${emailpasswd}
	                  echo "Testing Jenkins File"
				   """
				}
			}
		}
	}
}
