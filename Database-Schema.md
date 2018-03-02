
* post:     
  * id
  * f_key user_id
  * f_key comment_join_table
  * title
  * body
  * privacy_state
  * activity_type
  * timestamps
  * belongs_to user
  * has_many like_p_join_table
  * has_many comment_p_join_table
  * has_one workout
  * has_many photo_join_table
     
    
* user:      
  * id
  * fname
  * lname
  * password_digest
  * email
  * prof_pic
  * has_many posts
  * has_many workouts through posts
  * has many comments through comment_u_join_table
  * has many likes through like_u_join_table
     
    
* workout:     
  * id
  * f_key post_id
  * distance
  * distance_uom
  * duration
  * elevation
  * elevation_uom
  * date
  * activity_type
  * sub_activity_type
  * tags
  * options

  * belongs_to post
  * belongs_to user through post
     
    
* likes:   
  * id
  * f_key like_u_join_table
  * f_key like_p_join_table
  * belongs_to users through like_u_join_table
  * belongs_to post through like_p_join_table   
    
* comments:   
  * id
  * body
  * f_key comment_u_join_table
  * f_key comment_p_join_table
  * belongs_to users through comment_u_join_table
  * belongs_to post through comment_p_join_table   
    
* photo:  
  * id
  * data
  * f_key photo_join_table
  * belongs_to users through photo_join_table
     
    
  