# CRUD-operation
This is my first flask project
Author - Md sahil

from flask import Flask , request , jsonify

app = Flask(__name__)

users = {}

@app.route("/")
def home():
    return jsonify ({"message":"RUNNING>>>>|||||||||||||||||||"})

@app.route("/add",methods = ["POST"])
def username ():
    data = request.get_json()
    allowed = {"username","email"}  #yahi dono allowed hai bassss
    for key in data.keys():   #loop for checking both data again & again
        if key not in allowed :  #agar allowed me nhi hai toh invalid msg aayega 
            return jsonify({"error": f"invalid key < {key} > only username and email is allowed!!!"})
    username = data.get("username")
    email = data.get("email")
    if not email or not username:  #agar email aur username pass nahi karenge toh ye MSG show hoga 
        return jsonify ({"message":"plzzzzz provide both username and email"})
    
    users[username] = email    #add kar diye |||KEY and VALUE|||| username is a key and email is value|||
    return jsonify({"message": f"username {username} and their email is {email} is added successfully....||"})

@app.route('/show',methods = ['GET'])
def show_user():
    if not users :
        return jsonify ({"message": "There is no any user so plzzzz add some users!"})
    else:
        return jsonify(users)


@app.route('/update/<name>',methods = ['PUT'])
def update_user(name):
    data = request.get_json()

    new_name = data.get('name')
    new_age = data.get('age')
    
    #update name (update key)
    if name in users :
        # old user deleted
        del users[name]

    # update new user
        users [new_name] = new_age
        return jsonify({"message": f"old user {name} updated successfully"})
    else:
        return jsonify ({"message": f"user {name} is not found"})
    

@app.route('/delete/<name>',methods =['DELETE'])
def delete_user (name):

    if name in users:
        del users[name]
        return jsonify ({"message": f"user {name} is deleted successfully....."})
    else:
        return jsonify({"error": f"user {name} is not found here!!!"})



if __name__ == '__main__':
    app.run(debug=True)




    
