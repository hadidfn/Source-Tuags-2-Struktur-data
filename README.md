public class tugas2 {


    //Nilai Variabel 23, 34, 76, 23, 89, 4, 54, 16
    static void merge(int[] arr, int left, int mid, int right) {
        int n1 = mid - left + 1;
        int n2 = right - mid;
        int[] L = new int[n1];
        int[] R = new int[n2];
        for (int i = 0; i < n1; i++) L[i] = arr[left + i];
        for (int j = 0; j < n2; j++) R[j] = arr[mid + 1 + j];
        int i = 0, j = 0, k = left;
        while (i < n1 && j < n2) {
            if (L[i] >= R[j]) arr[k++] = L[i++];
            else arr[k++] = R[j++];
        }
        while (i < n1) arr[k++] = L[i++];
        while (j < n2) arr[k++] = R[j++];
    }

    static void mergeSort(int[] arr, int left, int right) {
        if (left < right) {
            int mid = (left + right) / 2;
            mergeSort(arr, left, mid);
            mergeSort(arr, mid + 1, right);
            merge(arr, left, mid, right);
        }
    }

    public static void main(String[] args) {
        int[] data = {23, 34, 76, 23, 89, 4, 54, 16};
        mergeSort(data, 0, data.length - 1);
        System.out.println("Data urut dari terbesar ke terkecil:");
        for (int n : data) System.out.print(n + " ");
    }

    
}




public class tugasb {

    //Nilai variabel 90, 56, 39, 79, 15, 46, 20,64
    static void countingSort(int[] arr) {
        int max = arr[0];
        for (int i = 1; i < arr.length; i++)
            if (arr[i] > max) max = arr[i];

        int[] count = new int[max + 1];
        for (int num : arr) count[num]++;

        int index = 0;
        for (int i = max; i >= 0; i--) {
            while (count[i] > 0) {
                arr[index++] = i;
                count[i]--;
            }
        }
    }

    public static void main(String[] args) {
        int[] data = {90, 56, 39, 79, 15, 46, 20, 64};
        countingSort(data);
        System.out.println("Data urut dari terbesar ke terkecil:");
        for (int n : data) System.out.print(n + " ");
    }
}

