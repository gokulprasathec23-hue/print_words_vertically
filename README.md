class Solution {
    public List<String> printVertically(String s) {
        ArrayList<String> res =new ArrayList<>();
        String arr[] =s.split("[\s]");
        int len =0;
        for(int i=0;i<arr.length;i++){
               len=Math.max(len,arr[i].length());
        }

        int i=0;
        while(i<len){
            StringBuilder r =new StringBuilder();
            for(int j=0;j<arr.length;j++){
               if(i<arr[j].length()){
                     String s1 =arr[j];
                     r.append(s1.charAt(i));
               }else{
                r.append(" ");
               }    
            }
            String st =String.valueOf(r).stripTrailing();
            res.add(st);
            i++;
        }
        return res;
    }
}
