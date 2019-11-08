User

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| password digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|

WatchList

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| companies_list 	| ??        	| ??                    	|
| user_id        	| integer   	| not null, foreign key 	|

belongs_to user

