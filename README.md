# reimagined-octo-fishstick
Y
package Domain;

public class Costumer {
    private String id ;
    private String name ;
    private String emil;
    private String gender;
    private String mobileNumber;
    public static string MehodcallEx_excuate = ture;
    public Costumer(String id, String name, String emil,String Gender) {
        this.id = id;
        this.name = name;
        this.emil = emil;
        this.gender = Gender;

    }
    public void setGender(String Gender) {
        this.gender = Gender;
    }
    public String getGender() {
        return gender;
    }
    
    public String getId() {
        return id;
    }
    public String getName(){
        return name;
    }
    public String getEmail(){
        return emil;
    }
    public String getMobileNemver(){
        return mobileNumber;
    }
    public void setId(String id) {
        this.id = id;
    }
    public void setName(String name) {
        this.name = name;
    }
    public void setEmail(String emil) {
        this.emil = emil;
    }
    public void setMobileNemver(String mobileNumber) {
        this.mobileNumber = mobileNumber;
    }
}
