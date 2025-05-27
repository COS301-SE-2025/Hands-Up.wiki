# Service Contract

| **Service Name** | **Operations**             | **Inputs**                      | **Outputs**                                                                 | **PreConditions**                        | **PostConditions**                              | **Errors**                                                  |
|------------------|----------------------------|----------------------------------|-----------------------------------------------------------------------------|------------------------------------------|--------------------------------------------------|-------------------------------------------------------------|
| UserProgress     | getLearningProgress(username) | Username (String, required)     | Learning Stats object (lessonsCompleted, streak, signsLearned, currentLevel) | Username must exist in the system        | Returns the correct user's learning progress    | 404 if username not found, 400 if username not provided     |
| UserProgress | updateUserProgress(username) | Username (String, required) & Learning Stats object (lessonsCompleted, signsLearned, streak, currentLevel) | Successful update response | Username must exist in the system | Learning stats updated in the database | 404 if username not found, 400 if username and learning stats not provided 

