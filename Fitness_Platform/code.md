users [icon: users, color: blue] {
  user_id string pk
  user_name string
  user_phone string
  user_adress string
  user_gender string
  user_joining date
  }

  trainer [icon:user,color: orange]{
  trainer_id string pk
  trainer_name string
  trainer_adress string
  trainer_phone string
  trainer_gender string
  }
 
subscription [icon: circle, color: blue] {
  subscription_id string pk
  user_id string fk
  trainer_id string fk
  plan_id string fk
  start_date date_timestamp
  end_date date_timestamp
  status string
}

payments [icon: payment] {
  payment_id string pk
  created_at date_timestamp
  subscription_id string fk
  amount decimal
  status string
  }

plans [icon: folder] {
  plan_id string pk
  plan_type string 
  plan_name string
}


progress [icon: check-circle, color: green] {
   progress_id string pk
   subscription_id string fk
   description text
   recorded_at date_timestamp
  
}


sessions [icon: check-circle, color: green] {
   session_id string pk
   subscription_id string fk
   start_time date_timestamp
   end_time date_timestamp
   created_at date_timestamp

}


users.user_id <  subscription.user_id
trainer.trainer_id  < subscription.trainer_id
plans.plan_id < subscription.plan_id

subscription.subscription_id < payments.subscription_id

subscription.subscription_id < progress.subscription_id

subscription.subscription_id < sessions.subscription_id

