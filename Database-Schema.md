User

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| password digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|

has_one portfolio
has_many companies through portfolio
has_many watchlists


Company

| column name   	| data type 	| details                   	|
|---------------	|-----------	|---------------------------	|
| id            	| integer   	| not null, primary key     	|
| company_name  	| string    	| not null                  	|
| symbol        	| string    	| not null, indexed, unique 	|
| price         	| integer   	| not null                  	|
| about         	| string    	| not null                  	|
| CEO           	| string    	|                           	|
| Employees     	| integer   	| not null                  	|
| Headquarters  	| string    	| not null                  	|
| Founded       	| integer   	| not null                  	|
| portfolio_id      	| integer   	| not null, indexed         	|
| collection_id 	| ??        	| ??                        	|
| watchlist_id  	| ??        	| ??                        	|

belongs_to portfolio
belongs_to user through portfolio
belongs_to collection 
belongs_to watchlist
has_many newsitems

WatchList

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| companies_list 	| ??        	| ??                    	|
| user_id        	| integer   	| not null, foreign key 	|

has_many companies
belongs_to user

Collection

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| name           	| string    	| not null              	|
| companies_list 	| ??        	| ??                    	|

has_many companies

News Item

| column_name 	| data_type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| title       	| string    	| not null              	|
| author      	| string    	| not null              	|
| body        	| string    	| not null              	|
| company_id  	| integer   	| not null              	|

belongs_to company

Portfolio 

| column_name    	| data_type 	| details               	|
|----------------	|-----------	|-----------------------	|
| id             	| integer   	| not null, primary key 	|
| companies_list 	| ??        	| ??                    	|
| user_id        	| integer   	| not null, foreign_key 	|

belongs_to user
has_many companies