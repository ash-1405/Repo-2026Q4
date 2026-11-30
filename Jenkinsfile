pipeline {
			agent {
					label {
							label 'slave-3'
							customWorkspace '/mnt/deploy'
						}
			}
			
			//triggers {
					//	githubPush()
			//}
			
			stages {
				
				stage ('git-clone') {
						
						steps {
								git branch: '2026Q4',
									url: 'https://github.com/ash-1405/Repo-2026Q4.git'
						}
				}
				
				stage ('deploy') {
						
						steps {
							sh 'sudo cp index.html /var/www/html'
							sh 'sudo chmod -R 777 /var/www/html'
						}
				}
			}
}
