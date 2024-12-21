`git clone https://github.com/atakanozguner/swe573-ozguner.git`  

`cd swe573-ozguner/`  

create necssary .env files:  

/frontend/swe573-app/.env:  
`REACT_APP_BACKEND_URL=http://localhost:8000`  

/backend/.env:  
`SECRET_KEY="3da63acb346a5eb4c95378ee83b90dcbe5229673c7eb9fa19b40c4745ac7d786"`  
`ALGORITHM="HS256"`  
`ACCESS_TOKEN_EXPIRE_MINUTES=30`  
`DATABASE_URL="postgresql://postgres:password@db/swe573_database"`  