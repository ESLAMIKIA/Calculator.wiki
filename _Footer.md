fun onDigitClick(view: View) {
        currentInput += (view as Button).text
        binding.textView.text = currentInput
    }
i use This function to make my app button Wrok 