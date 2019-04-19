# Application how to continue run? when remote terminal closed
## nohup

    $ nohub ./yourapp.sh $    # result print to "nohup.out"
    $ jobs  # check all back end program.
    $ fg %id  # back to fore end. 
    if you close terminal, it can't back to fore end. 
    $ ps -aux | grep yourapp  # check your backend program.
    $ pkill yourapp # kill yourapp

## Screen

