# User

| column_name     	| data_type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| email           	| string    	| not null, indexed, unique 	|
| first_name      	| string    	| not null                  	|
| last_name       	| string    	| not null                  	|
| account_balance 	| $$ ???       	| not null                  	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|

* has_many watchLists
* has_many holdings

# Holding

| column_name 	| data_type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null              	|
| company_id  	| integer   	| ??????                	|
| num_shares  	| integer   	| not null              	|
| cost_basis  	| $$ ???    	| not null              	|

* belongs_to user
* belongs_to company???

# WatchList

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| companies_list 	| ??        	| ??                    	|
| user_id        	| integer   	| not null, foreign key 	|

* belongs_to user
* has_many companies

